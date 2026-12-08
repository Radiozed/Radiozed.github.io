---
title: "AHT20 温湿度传感器：I2C 协议、CRC8 校验与通用驱动"
description: "出厂校准的 I2C 温湿度一体传感器 AHT20 完整使用指南，含状态字校准检查、CRC-8 校验、浮点换算公式推导与 STM32 HAL 驱动源码。"
pubDate: 2026-12-08
tags: ["AHT20", "温湿度", "传感器", "I2C", "STM32"]
platform: "通用"
category: "传感器"
difficulty: "入门"
---

AHT20 是奥松电子推出的新一代数字温湿度传感器，相比老一代 DHT11/DHT22 精度高得多，通信也换成了标准 I2C，不用再去抠微秒级单总线时序，在 STM32、ESP32 和树莓派上都能很稳地跑起来。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 供电电压 | 2.0V ~ 5.5V | 常用 3.3V，可直接接 STM32 / ESP32 |
| 通信接口 | I2C（最高 400kHz） | 7 位从机地址固定为 `0x38` |
| 温度范围 / 精度 | -40°C ~ +85°C / ±0.3°C | 20 位分辨率 |
| 湿度范围 / 精度 | 0 ~ 100% RH / ±2% RH | 20 位分辨率 |
| 测量耗时 | ~80ms | 发完触发测量命令后必须等转换完成 |
| 校验方式 | CRC-8（多项式 `0x31`，初值 `0xFF`） | 第 7 字节为前 6 字节校验值 |

## 硬件接线说明

| AHT20 引脚 | 功能说明 | STM32F103 (I2C1) | ESP32 (默认 I2C) |
|-----------|---------|------------------|-----------------|
| VIN / VCC | 电源输入 (3.3V) | 3.3V | 3.3V |
| GND | 电源地 | GND | GND |
| SCL | I2C 时钟线 | PB6 | GPIO22 |
| SDA | I2C 数据线 | PB7 | GPIO21 |

```text
STM32F103 / ESP32         AHT20 模块
   3.3V ────────────────► VIN
   GND  ────────────────► GND
   SCL  ────┬───────────► SCL
            └─ 4.7kΩ ─► 3.3V (若模块无内置上拉)
   SDA  ────┬───────────► SDA
            └─ 4.7kΩ ─► 3.3V (若模块无内置上拉)
```

> **注意**：市面常见 4 针 AHT20 模块背面通常已经焊了 10kΩ 上拉电阻；如果自己画板直焊芯片，务必在 SCL 和 SDA 上各接一颗 **4.7kΩ 上拉到 3.3V**。

## 通信协议与换算公式

### 1. 命令集

| 命令字节 | 参数字节 | 作用 |
|---------|---------|------|
| `0x71` | 无 | 读取 1 字节状态字（Bit[3] = 1 表示已校准，Bit[7] = 0 表示空闲） |
| `0xBE` | `0x08, 0x00` | 初始化并加载内部校准系数 |
| `0xAC` | `0x33, 0x00` | 触发一次温湿度测量 |
| `0xBA` | 无 | 软件复位（复位后需等待 ≥ 20ms） |

### 2. 初始化与采集流程

1. 上电后先延时 **40ms**，等传感器内部基准稳定。
2. 读状态字节 `0x71`；如果 `(status & 0x08) == 0`，发送初始化命令 `0xBE 0x08 0x00` 并延时 **10ms**。
3. 发送触发测量命令 `0xAC 0x33 0x00`。
4. 延时 **80ms**（或轮询状态字节直到 `Bit[7] == 0`）。
5. 连续读取 **7 个字节**：`[Status, H1, H2, H3_T1, T2, T3, CRC8]`。
6. 对前 6 字节计算 CRC-8 与第 7 字节比对，校验通过后拼出两个 20 位原始值。

### 3. 20 位数据拼接与物理量换算

读出的 6 字节有效数据布局如下：

- **20 位湿度原始值 `S_RH`**：`((uint32_t)buf[1] << 12) | ((uint32_t)buf[2] << 4) | (buf[3] >> 4)`
- **20 位温度原始值 `S_T`**：`(((uint32_t)buf[3] & 0x0F) << 16) | ((uint32_t)buf[4] << 8) | buf[5]`

换算为工程单位（2²⁰ = 1048576）：

- 相对湿度：`RH(%) = (S_RH / 1048576.0f) * 100.0f`
- 摄氏温度：`T(°C) = (S_T / 1048576.0f) * 200.0f - 50.0f`

## STM32 HAL 驱动源码

以下驱动只依赖 `I2C_HandleTypeDef` 和 `HAL_Delay`，换到 ESP-IDF / Linux / 模拟 I2C 时只需替换 `HAL_I2C_Master_Transmit` 与 `HAL_I2C_Master_Receive` 两行即可。

### aht20.h

```c
#ifndef __AHT20_H
#define __AHT20_H

#include "stm32f1xx_hal.h"
#include <stdint.h>

/* AHT20 7-bit 地址 0x38，HAL 库需要左移 1 位 */
#define AHT20_I2C_ADDR    (0x38U << 1)

typedef enum {
    AHT20_OK = 0,
    AHT20_ERR_I2C,
    AHT20_ERR_TIMEOUT,
    AHT20_ERR_CRC,
    AHT20_ERR_CALIB
} AHT20_Status_t;

typedef struct {
    float temperature;   /* 单位：°C */
    float humidity;      /* 单位：%RH */
} AHT20_Data_t;

AHT20_Status_t AHT20_Init(I2C_HandleTypeDef *hi2c);
AHT20_Status_t AHT20_SoftReset(I2C_HandleTypeDef *hi2c);
AHT20_Status_t AHT20_Read(I2C_HandleTypeDef *hi2c, AHT20_Data_t *out);

#endif
```

### aht20.c

```c
#include "aht20.h"

#define AHT20_CMD_INIT       0xBEU
#define AHT20_CMD_TRIGGER    0xACU
#define AHT20_CMD_SOFTRESET  0xBAU
#define AHT20_CMD_STATUS     0x71U

#define AHT20_I2C_TIMEOUT    100U

/* CRC-8: poly = 0x31 (x^8 + x^5 + x^4 + 1), init = 0xFF */
static uint8_t aht20_crc8(const uint8_t *data, uint8_t len)
{
    uint8_t crc = 0xFFU;
    for (uint8_t i = 0; i < len; i++) {
        crc ^= data[i];
        for (uint8_t b = 0; b < 8; b++) {
            if (crc & 0x80U) {
                crc = (uint8_t)((crc << 1) ^ 0x31U);
            } else {
                crc <<= 1;
            }
        }
    }
    return crc;
}

static AHT20_Status_t aht20_read_status(I2C_HandleTypeDef *hi2c, uint8_t *status)
{
    uint8_t cmd = AHT20_CMD_STATUS;
    if (HAL_I2C_Master_Transmit(hi2c, AHT20_I2C_ADDR, &cmd, 1, AHT20_I2C_TIMEOUT) != HAL_OK) {
        return AHT20_ERR_I2C;
    }
    if (HAL_I2C_Master_Receive(hi2c, AHT20_I2C_ADDR, status, 1, AHT20_I2C_TIMEOUT) != HAL_OK) {
        return AHT20_ERR_I2C;
    }
    return AHT20_OK;
}

AHT20_Status_t AHT20_SoftReset(I2C_HandleTypeDef *hi2c)
{
    uint8_t cmd = AHT20_CMD_SOFTRESET;
    if (HAL_I2C_Master_Transmit(hi2c, AHT20_I2C_ADDR, &cmd, 1, AHT20_I2C_TIMEOUT) != HAL_OK) {
        return AHT20_ERR_I2C;
    }
    HAL_Delay(20);
    return AHT20_OK;
}

AHT20_Status_t AHT20_Init(I2C_HandleTypeDef *hi2c)
{
    uint8_t status = 0;
    HAL_Delay(40);  /* 上电稳定时间 */

    if (aht20_read_status(hi2c, &status) != AHT20_OK) {
        return AHT20_ERR_I2C;
    }

    /* Bit3 == 0 表示尚未校准，发送初始化命令 */
    if ((status & 0x08U) == 0U) {
        uint8_t init_cmd[3] = { AHT20_CMD_INIT, 0x08U, 0x00U };
        if (HAL_I2C_Master_Transmit(hi2c, AHT20_I2C_ADDR, init_cmd, 3, AHT20_I2C_TIMEOUT) != HAL_OK) {
            return AHT20_ERR_I2C;
        }
        HAL_Delay(10);

        if (aht20_read_status(hi2c, &status) != AHT20_OK) {
            return AHT20_ERR_I2C;
        }
        if ((status & 0x08U) == 0U) {
            return AHT20_ERR_CALIB;
        }
    }
    return AHT20_OK;
}

AHT20_Status_t AHT20_Read(I2C_HandleTypeDef *hi2c, AHT20_Data_t *out)
{
    uint8_t trig[3] = { AHT20_CMD_TRIGGER, 0x33U, 0x00U };
    uint8_t buf[7]  = { 0 };

    if (HAL_I2C_Master_Transmit(hi2c, AHT20_I2C_ADDR, trig, 3, AHT20_I2C_TIMEOUT) != HAL_OK) {
        return AHT20_ERR_I2C;
    }

    /* 轮询忙标志 Bit7，最多等待 120ms */
    HAL_Delay(80);
    for (uint8_t retry = 0; retry < 5; retry++) {
        if (HAL_I2C_Master_Receive(hi2c, AHT20_I2C_ADDR, buf, 7, AHT20_I2C_TIMEOUT) != HAL_OK) {
            return AHT20_ERR_I2C;
        }
        if ((buf[0] & 0x80U) == 0U) {
            break;
        }
        if (retry == 4) {
            return AHT20_ERR_TIMEOUT;
        }
        HAL_Delay(10);
    }

    /* 校验第 7 字节 CRC-8 */
    if (aht20_crc8(buf, 6) != buf[6]) {
        return AHT20_ERR_CRC;
    }

    uint32_t raw_humi = ((uint32_t)buf[1] << 12) | ((uint32_t)buf[2] << 4) | (buf[3] >> 4);
    uint32_t raw_temp = (((uint32_t)buf[3] & 0x0FU) << 16) | ((uint32_t)buf[4] << 8) | buf[5];

    out->humidity    = ((float)raw_humi / 1048576.0f) * 100.0f;
    out->temperature = ((float)raw_temp / 1048576.0f) * 200.0f - 50.0f;
    return AHT20_OK;
}
```

### 最小调用例程（main.c）

```c
#include "aht20.h"
#include <stdio.h>

extern I2C_HandleTypeDef hi2c1;

void app_aht20_demo(void)
{
    AHT20_Data_t env;

    if (AHT20_Init(&hi2c1) != AHT20_OK) {
        printf("AHT20 init failed!\r\n");
        return;
    }

    for (;;) {
        AHT20_Status_t ret = AHT20_Read(&hi2c1, &env);
        if (ret == AHT20_OK) {
            printf("Temp: %.2f C, Humi: %.2f %%\r\n", env.temperature, env.humidity);
        } else {
            printf("AHT20 read err: %d\r\n", ret);
        }
        HAL_Delay(2000);  /* 建议采样间隔 >= 2s，避免芯片自发热导致温度偏高 */
    }
}
```

## 踩坑记录

1. **连续高频采样导致温度越测越高**：AHT20 每次测量内部加热与 ADC 都会耗电，如果 100ms 读一次，读数会比室温高 1~2°C；实际工程建议间隔 **2 秒以上**。
2. **上电立刻发命令没 ACK**：AHT20 上电后至少需要 40ms 启动时间，初始化前务必加 `HAL_Delay(40)`。
3. **STM32 HAL 的 I2C 地址左移问题**：手册里写的 7 位地址是 `0x38`，HAL 库函数要求传入 8 位地址 `0x38 << 1`（即 `0x70`），直接传 `0x38` 永远收不到 ACK。
4. **别省 CRC 校验**：长杜邦线或附近有电机干扰时偶尔会读出跳变值，把第 7 字节 CRC-8 加上能挡掉 99% 的异常数据。
