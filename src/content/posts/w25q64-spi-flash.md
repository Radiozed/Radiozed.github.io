---
title: "STM32 + W25Q64 SPI Flash：扇区擦除、页编程与跨页写入封装"
description: "8MB 串行 NOR Flash（W25Q64）驱动与使用说明，详解 JEDEC ID 读取、写使能/忙等待、4KB 扇区擦除以及自动处理 256 字节页边界的通用写入函数。"
pubDate: 2026-12-08
tags: ["STM32", "W25Q64", "Flash", "存储", "SPI"]
platform: "STM32"
category: "存储"
difficulty: "进阶"
---

当片内 Flash 不够存字库、配置参数或运行日志时，外挂一颗 8 脚的 **W25Q64**（8MB = 64Mbit）是最省钱也最稳妥的方案。NOR Flash 的写入规则和 RAM 完全不同，最容易踩的坑就是「**只能把 1 写成 0**」和「**跨 256 字节页边界会回卷覆盖**」。

## 核心参数与存储结构

| 层级 | 数量 | 单块容量 | 说明 |
|------|------|---------|------|
| 整片 W25Q64 | 1 | 8 MB (`0x000000` ~ `0x7FFFFF`) | 24 位地址寻址 |
| 块（Block） | 128 | 64 KB | 支持 64KB 块擦除（`0xD8`） |
| 扇区（Sector） | 2048 | 4 KB（4096 字节） | **最小擦除单位**（`0x20`），擦除后全为 `0xFF` |
| 页（Page） | 32768 | 256 字节 | **单次最大编程单位**（`0x02`） |

- **供电电压**：2.7V ~ 3.6V（**绝对不能接 5V！**）
- **SPI 模式**：Mode 0 (`CPOL=0, CPHA=0`) 或 Mode 3 (`CPOL=1, CPHA=1`)，MSB 先行
- **JEDEC ID**：W25Q64 读 `0x9F` 返回 `0xEF 0x40 0x17`（W25Q32 为 `0x16`，W25Q128 为 `0x18`）

## 硬件接线说明

| W25Q64 引脚 | 功能说明 | STM32F103 (SPI1) |
|------------|---------|------------------|
| VCC | 3.3V 电源 | 3.3V |
| GND | 地线 | GND |
| CS | 片选（低电平有效） | PA4（软件 GPIO 控制） |
| CLK | SPI 时钟 | PA5 (SPI1_SCK) |
| DO (MISO) | 主入从出 | PA6 (SPI1_MISO) |
| DI (MOSI) | 主出从入 | PA7 (SPI1_MOSI) |

```text
STM32F103C8T6            W25Q64 模块
   3.3V ────────────────► VCC
   GND  ────────────────► GND
   PA4  ────────────────► CS  (软件拉低/拉高)
   PA5  ────────────────► CLK
   PA6  ◄─────────────── DO  (MISO)
   PA7  ────────────────► DI  (MOSI)
```

## 常用指令集速查

| 指令码 | 名称 | 必须先发 `0x06`？ | 说明 |
|-------|------|------------------|------|
| `0x9F` | Read JEDEC ID | 否 | 读 3 字节厂商 + 器件容量 ID |
| `0x06` | Write Enable | — | 每次擦除或页编程前都必须先发一次 |
| `0x05` | Read Status Reg 1 | 否 | `Bit[0] == 1` 表示内部正在擦/写（BUSY） |
| `0x03` | Read Data | 否 | 任意地址连续读出，无页边界限制 |
| `0x02` | Page Program | **是** | 最多写 256 字节，不能跨页边界 |
| `0x20` | Sector Erase (4KB) | **是** | 擦除地址所在的 4KB 扇区（耗时约 45~400ms） |

## STM32 HAL 驱动源码（含自动分页写入）

### w25q64.h

```c
#ifndef __W25Q64_H
#define __W25Q64_H

#include "stm32f1xx_hal.h"
#include <stdint.h>

#define W25Q_CS_PORT      GPIOA
#define W25Q_CS_PIN       GPIO_PIN_4
#define W25Q_PAGE_SIZE    256U
#define W25Q_SECTOR_SIZE  4096U

uint32_t W25Q64_ReadJEDECID(SPI_HandleTypeDef *hspi);
HAL_StatusTypeDef W25Q64_EraseSector(SPI_HandleTypeDef *hspi, uint32_t addr);
HAL_StatusTypeDef W25Q64_Read(SPI_HandleTypeDef *hspi, uint32_t addr, uint8_t *buf, uint32_t len);
HAL_StatusTypeDef W25Q64_WriteNoErase(SPI_HandleTypeDef *hspi, uint32_t addr, const uint8_t *data, uint32_t len);

#endif
```

### w25q64.c

```c
#include "w25q64.h"

#define CMD_WRITE_ENABLE   0x06U
#define CMD_READ_SR1       0x05U
#define CMD_READ_DATA      0x03U
#define CMD_PAGE_PROGRAM   0x02U
#define CMD_SECTOR_ERASE   0x20U
#define CMD_JEDEC_ID       0x9FU

#define CS_LOW()   HAL_GPIO_WritePin(W25Q_CS_PORT, W25Q_CS_PIN, GPIO_PIN_RESET)
#define CS_HIGH()  HAL_GPIO_WritePin(W25Q_CS_PORT, W25Q_CS_PIN, GPIO_PIN_SET)

static HAL_StatusTypeDef wait_busy(SPI_HandleTypeDef *hspi, uint32_t timeout_ms)
{
    uint8_t cmd = CMD_READ_SR1;
    uint8_t sr1 = 0;
    uint32_t start = HAL_GetTick();

    do {
        CS_LOW();
        HAL_SPI_Transmit(hspi, &cmd, 1, 50);
        HAL_SPI_Receive(hspi, &sr1, 1, 50);
        CS_HIGH();
        if ((sr1 & 0x01U) == 0U) {
            return HAL_OK;
        }
    } while ((HAL_GetTick() - start) < timeout_ms);

    return HAL_TIMEOUT;
}

static void write_enable(SPI_HandleTypeDef *hspi)
{
    uint8_t cmd = CMD_WRITE_ENABLE;
    CS_LOW();
    HAL_SPI_Transmit(hspi, &cmd, 1, 50);
    CS_HIGH();
}

uint32_t W25Q64_ReadJEDECID(SPI_HandleTypeDef *hspi)
{
    uint8_t cmd = CMD_JEDEC_ID;
    uint8_t id[3] = { 0 };

    CS_LOW();
    HAL_SPI_Transmit(hspi, &cmd, 1, 50);
    HAL_SPI_Receive(hspi, id, 3, 50);
    CS_HIGH();

    return ((uint32_t)id[0] << 16) | ((uint32_t)id[1] << 8) | id[2];
}

HAL_StatusTypeDef W25Q64_EraseSector(SPI_HandleTypeDef *hspi, uint32_t addr)
{
    uint8_t frame[4] = {
        CMD_SECTOR_ERASE,
        (uint8_t)(addr >> 16),
        (uint8_t)(addr >> 8),
        (uint8_t)(addr)
    };

    write_enable(hspi);
    CS_LOW();
    HAL_StatusTypeDef ret = HAL_SPI_Transmit(hspi, frame, 4, 50);
    CS_HIGH();
    if (ret != HAL_OK) return ret;

    return wait_busy(hspi, 1000);
}

HAL_StatusTypeDef W25Q64_Read(SPI_HandleTypeDef *hspi, uint32_t addr, uint8_t *buf, uint32_t len)
{
    uint8_t frame[4] = {
        CMD_READ_DATA,
        (uint8_t)(addr >> 16),
        (uint8_t)(addr >> 8),
        (uint8_t)(addr)
    };

    CS_LOW();
    HAL_StatusTypeDef ret = HAL_SPI_Transmit(hspi, frame, 4, 50);
    if (ret == HAL_OK) {
        ret = HAL_SPI_Receive(hspi, buf, (uint16_t)len, 500);
    }
    CS_HIGH();
    return ret;
}

static HAL_StatusTypeDef write_page(SPI_HandleTypeDef *hspi, uint32_t addr, const uint8_t *data, uint16_t len)
{
    uint8_t frame[4] = {
        CMD_PAGE_PROGRAM,
        (uint8_t)(addr >> 16),
        (uint8_t)(addr >> 8),
        (uint8_t)(addr)
    };

    write_enable(hspi);
    CS_LOW();
    HAL_StatusTypeDef ret = HAL_SPI_Transmit(hspi, frame, 4, 50);
    if (ret == HAL_OK) {
        ret = HAL_SPI_Transmit(hspi, (uint8_t *)data, len, 200);
    }
    CS_HIGH();
    if (ret != HAL_OK) return ret;

    return wait_busy(hspi, 100);
}

/* 自动按 256 字节页边界拆分写入（调用前需确保目标扇区已擦除为 0xFF） */
HAL_StatusTypeDef W25Q64_WriteNoErase(SPI_HandleTypeDef *hspi, uint32_t addr, const uint8_t *data, uint32_t len)
{
    while (len > 0U) {
        uint32_t page_remain = W25Q_PAGE_SIZE - (addr % W25Q_PAGE_SIZE);
        uint16_t chunk = (uint16_t)((len < page_remain) ? len : page_remain);

        HAL_StatusTypeDef ret = write_page(hspi, addr, data, chunk);
        if (ret != HAL_OK) return ret;

        addr += chunk;
        data += chunk;
        len  -= chunk;
    }
    return HAL_OK;
}
```

### 最小调用例程

```c
#include "w25q64.h"
#include <stdio.h>
#include <string.h>

extern SPI_HandleTypeDef hspi1;

void app_w25q64_demo(void)
{
    uint32_t id = W25Q64_ReadJEDECID(&hspi1);
    printf("W25Q64 JEDEC ID = 0x%06lX\r\n", (unsigned long)id);  /* 正常应为 0xEF4017 */

    const uint32_t test_addr = 0x000000U;
    const char *msg = "Hello Sakukaze Lab W25Q64!";
    char rx[64] = { 0 };

    /* 1. 擦除第 0 扇区 (0x000000 ~ 0x000FFF) */
    W25Q64_EraseSector(&hspi1, test_addr);

    /* 2. 写入字符串 */
    W25Q64_WriteNoErase(&hspi1, test_addr, (const uint8_t *)msg, strlen(msg) + 1);

    /* 3. 读回校验 */
    W25Q64_Read(&hspi1, test_addr, (uint8_t *)rx, sizeof(rx) - 1);
    printf("Read back: %s\r\n", rx);
}
```

## 踩坑记录

1. **没擦除直接覆盖写，数据变成乱码**：NOR Flash 只能把 bit 从 `1` 改成 `0`，不能从 `0` 改回 `1`，改写旧数据前必须先 `EraseSector` 把整扇区变回 `0xFF`。
2. **跨页写入发生「头尾覆盖」**：从地址 `0x0000F0` 一次性写 32 字节时，最后 16 字节不会写到 `0x000100`，而是回卷覆盖 `0x000000`！务必使用上面带 `page_remain` 拆分的 `W25Q64_WriteNoErase`。
3. **写使能 `0x06` 是一次性的**：每次 `Page Program` 或 `Sector Erase` 完成后硬件会自动清零 WEL 位，循环分页写时**每一页之前**都要重新发 `0x06`。
4. **注意扇区擦写寿命**：W25Q64 单个扇区约 10 万次擦写寿命，千万别放进 `while(1)` 主循环里无延时狂擦同一个扇区，否则几分钟就能把扇区写废。
