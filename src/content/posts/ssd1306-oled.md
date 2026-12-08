---
title: "STM32 + SSD1306 0.96 寸 OLED：双缓冲显存与绘图驱动"
description: "0.96 寸 128×64 I2C OLED 显示屏（SSD1306）完整驱动指南，涵盖显存页寻址、初始化序列、画点/画线/字符显示 API 与防花屏经验。"
pubDate: 2026-12-08
tags: ["STM32", "SSD1306", "OLED", "显示屏", "I2C"]
platform: "STM32"
category: "显示"
difficulty: "入门"
---

0.96 寸 I2C OLED（主控芯片 SSD1306，分辨率 128×64）几乎是嵌入式调参神器——4 根线就能接上，自发光对比度高，不用背光电路，很适合用来实时显示传感器数值、IP 地址和调试菜单。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 分辨率 | 128 × 64 像素 | 分为 8 页（Page 0~7），每页高 8 像素、宽 128 列 |
| 显存占用 | 1024 字节（1KB） | `128 × 64 / 8 = 1024` 字节 |
| 供电电压 | 3.3V ~ 5V | 内部自带电荷泵升压，必须发 `0x8D 0x14` 开启 |
| 通信接口 | I2C（400kHz） | 7 位地址通常为 `0x3C`（8 位写地址 `0x78`） |

## 硬件接线说明

| OLED 引脚 | 功能说明 | STM32F103 (I2C1) |
|----------|---------|------------------|
| GND | 地线 | GND |
| VCC | 3.3V 电源 | 3.3V |
| SCL | I2C 时钟线 | PB6 |
| SDA | I2C 数据线 | PB7 |

```text
STM32F103C8T6             0.96" OLED (SSD1306)
   3.3V ────────────────► VCC
   GND  ────────────────► GND
   PB6  ────────────────► SCL
   PB7  ────────────────► SDA
```

> **注意**：买回来的 4 针 OLED 排针顺序有两种（`GND-VCC-SCL-SDA` 和 `VCC-GND-SCL-SDA`），插面包板前一定先看清丝印，接反电源会瞬间烧毁内部升压管。

## 显存结构与 I2C 控制字节

SSD1306 通过 I2C 传输时，每个数据包第一字节必须是**控制字节**：
- `0x00`：后续字节是**命令（Command）**
- `0x40`：后续字节是**显存数据（GDDRAM Data）**

在本地 RAM 里开一个 `uint8_t gram[8][128]` 帧缓冲，画点、画线、写字全部在内存里完成，最后调一次 `SSD1306_Flush()` 一次性刷屏，既不会闪烁，也方便后续接入 DMA 刷屏。

**像素坐标 `(x, y)` 映射到显存字节：**
- 页号：`page = y >> 3`（即 `y / 8`）
- 位偏移：`bit = y & 0x07`（即 `y % 8`，低位在上、高位在下）
- 置亮：`gram[page][x] |= (1U << bit)`

## STM32 HAL 驱动源码

### ssd1306.h

```c
#ifndef __SSD1306_H
#define __SSD1306_H

#include "stm32f1xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define SSD1306_I2C_ADDR    (0x3CU << 1)   /* 0x78，部分模块为 0x3D<<1 */
#define SSD1306_WIDTH       128U
#define SSD1306_HEIGHT      64U

HAL_StatusTypeDef SSD1306_Init(I2C_HandleTypeDef *hi2c);
void SSD1306_Clear(void);
void SSD1306_DrawPixel(uint8_t x, uint8_t y, bool on);
void SSD1306_DrawHLine(uint8_t x, uint8_t y, uint8_t w, bool on);
void SSD1306_DrawRect(uint8_t x, uint8_t y, uint8_t w, uint8_t h, bool on);
void SSD1306_DrawChar6x8(uint8_t x, uint8_t y, char ch);
void SSD1306_DrawString(uint8_t x, uint8_t y, const char *str);
HAL_StatusTypeDef SSD1306_Flush(I2C_HandleTypeDef *hi2c);

#endif
```

### ssd1306.c

```c
#include "ssd1306.h"
#include <string.h>

/* 8 页 × 128 列 = 1024 字节显存 */
static uint8_t s_gram[8][SSD1306_WIDTH];

/* 精简 5×7 ASCII 字模（可按需扩展到 0x20~0x7E 完整字库） */
static const uint8_t FONT_5X7[][5] = {
    /* ' ' (0x20) */ {0x00,0x00,0x00,0x00,0x00},
    /* '!' (0x21) */ {0x00,0x00,0x5F,0x00,0x00},
    /* '.' (0x2E) */ {0x00,0x60,0x60,0x00,0x00},
    /* ':' (0x3A) */ {0x00,0x36,0x36,0x00,0x00},
    /* '-' (0x2D) */ {0x08,0x08,0x08,0x08,0x08},
    /* '%' (0x25) */ {0x23,0x13,0x08,0x64,0x62},
    /* '0'-'9'    */ {0x3E,0x51,0x49,0x45,0x3E}, {0x00,0x42,0x7F,0x40,0x00},
                     {0x42,0x61,0x51,0x49,0x46}, {0x21,0x41,0x45,0x4B,0x31},
                     {0x18,0x14,0x12,0x7F,0x10}, {0x27,0x45,0x45,0x45,0x39},
                     {0x3C,0x4A,0x49,0x49,0x30}, {0x01,0x71,0x09,0x05,0x03},
                     {0x36,0x49,0x49,0x49,0x36}, {0x06,0x49,0x49,0x29,0x1E},
    /* 'A','C','E','H','M','O','P','R','S','T' */
                     {0x7E,0x11,0x11,0x11,0x7E}, {0x3E,0x41,0x41,0x41,0x22},
                     {0x7F,0x49,0x49,0x49,0x41}, {0x7F,0x08,0x08,0x08,0x7F},
                     {0x7F,0x02,0x0C,0x02,0x7F}, {0x3E,0x41,0x41,0x41,0x3E},
                     {0x7F,0x09,0x09,0x09,0x06}, {0x7F,0x09,0x19,0x29,0x46},
                     {0x46,0x49,0x49,0x49,0x31}, {0x01,0x01,0x7F,0x01,0x01}
};

static const uint8_t *lookup_glyph(char ch)
{
    if (ch >= 'a' && ch <= 'z') ch = (char)(ch - 'a' + 'A');
    if (ch == ' ') return FONT_5X7[0];
    if (ch == '!') return FONT_5X7[1];
    if (ch == '.') return FONT_5X7[2];
    if (ch == ':') return FONT_5X7[3];
    if (ch == '-') return FONT_5X7[4];
    if (ch == '%') return FONT_5X7[5];
    if (ch >= '0' && ch <= '9') return FONT_5X7[6 + (ch - '0')];
    switch (ch) {
        case 'A': return FONT_5X7[16]; case 'C': return FONT_5X7[17];
        case 'E': return FONT_5X7[18]; case 'H': return FONT_5X7[19];
        case 'M': return FONT_5X7[20]; case 'O': return FONT_5X7[21];
        case 'P': return FONT_5X7[22]; case 'R': return FONT_5X7[23];
        case 'S': return FONT_5X7[24]; case 'T': return FONT_5X7[25];
        default:  return FONT_5X7[0];
    }
}

static HAL_StatusTypeDef write_cmd(I2C_HandleTypeDef *hi2c, uint8_t cmd)
{
    uint8_t buf[2] = { 0x00U, cmd };
    return HAL_I2C_Master_Transmit(hi2c, SSD1306_I2C_ADDR, buf, 2, 50);
}

HAL_StatusTypeDef SSD1306_Init(I2C_HandleTypeDef *hi2c)
{
    static const uint8_t init_seq[] = {
        0xAE,       /* 关显示 */
        0xD5, 0x80, /* 时钟分频 */
        0xA8, 0x3F, /* 复用率 1/64 */
        0xD3, 0x00, /* 显示偏移 0 */
        0x40,       /* 起始行 0 */
        0x8D, 0x14, /* 开启内部电荷泵（关键！） */
        0x20, 0x02, /* 页地址模式 */
        0xA1,       /* 左右正常映射 */
        0xC8,       /* 上下正常扫描 */
        0xDA, 0x12, /* COM 引脚硬件配置 */
        0x81, 0xCF, /* 对比度 */
        0xD9, 0xF1, /* 预充电周期 */
        0xDB, 0x40, /* VCOMH 电压 */
        0xA4,       /* 跟随显存内容显示 */
        0xA6,       /* 正常显示（0xA7 为反色） */
        0xAF        /* 开显示 */
    };

    HAL_Delay(100);
    for (uint8_t i = 0; i < sizeof(init_seq); i++) {
        if (write_cmd(hi2c, init_seq[i]) != HAL_OK) {
            return HAL_ERROR;
        }
    }

    SSD1306_Clear();
    return SSD1306_Flush(hi2c);
}

void SSD1306_Clear(void)
{
    memset(s_gram, 0, sizeof(s_gram));
}

void SSD1306_DrawPixel(uint8_t x, uint8_t y, bool on)
{
    if (x >= SSD1306_WIDTH || y >= SSD1306_HEIGHT) return;
    if (on) {
        s_gram[y >> 3][x] |= (uint8_t)(1U << (y & 0x07U));
    } else {
        s_gram[y >> 3][x] &= (uint8_t)~(1U << (y & 0x07U));
    }
}

void SSD1306_DrawHLine(uint8_t x, uint8_t y, uint8_t w, bool on)
{
    for (uint8_t i = 0; i < w; i++) {
        SSD1306_DrawPixel((uint8_t)(x + i), y, on);
    }
}

void SSD1306_DrawRect(uint8_t x, uint8_t y, uint8_t w, uint8_t h, bool on)
{
    SSD1306_DrawHLine(x, y, w, on);
    SSD1306_DrawHLine(x, (uint8_t)(y + h - 1), w, on);
    for (uint8_t i = 0; i < h; i++) {
        SSD1306_DrawPixel(x, (uint8_t)(y + i), on);
        SSD1306_DrawPixel((uint8_t)(x + w - 1), (uint8_t)(y + i), on);
    }
}

void SSD1306_DrawChar6x8(uint8_t x, uint8_t y, char ch)
{
    const uint8_t *col = lookup_glyph(ch);
    for (uint8_t i = 0; i < 5; i++) {
        uint8_t line = col[i];
        for (uint8_t row = 0; row < 8; row++) {
            SSD1306_DrawPixel((uint8_t)(x + i), (uint8_t)(y + row), (line >> row) & 0x01U);
        }
    }
}

void SSD1306_DrawString(uint8_t x, uint8_t y, const char *str)
{
    while (*str) {
        if (x + 6 > SSD1306_WIDTH) break;
        SSD1306_DrawChar6x8(x, y, *str++);
        x = (uint8_t)(x + 6);
    }
}

HAL_StatusTypeDef SSD1306_Flush(I2C_HandleTypeDef *hi2c)
{
    uint8_t tx[1 + SSD1306_WIDTH];
    tx[0] = 0x40U;

    for (uint8_t page = 0; page < 8; page++) {
        if (write_cmd(hi2c, (uint8_t)(0xB0U + page)) != HAL_OK) return HAL_ERROR;
        if (write_cmd(hi2c, 0x00U) != HAL_OK) return HAL_ERROR;  /* 列低 4 位（SH1106 改为 0x02） */
        if (write_cmd(hi2c, 0x10U) != HAL_OK) return HAL_ERROR;  /* 列高 4 位 */

        memcpy(&tx[1], s_gram[page], SSD1306_WIDTH);
        if (HAL_I2C_Master_Transmit(hi2c, SSD1306_I2C_ADDR, tx, sizeof(tx), 100) != HAL_OK) {
            return HAL_ERROR;
        }
    }
    return HAL_OK;
}
```

### 最小调用例程

```c
#include "ssd1306.h"
#include <stdio.h>

extern I2C_HandleTypeDef hi2c1;

void app_oled_demo(void)
{
    char line[24];
    float temp = 24.8f;

    if (SSD1306_Init(&hi2c1) != HAL_OK) {
        return;
    }

    SSD1306_Clear();
    SSD1306_DrawRect(0, 0, 128, 64, true);
    SSD1306_DrawString(10, 10, "STM32 OLED");
    snprintf(line, sizeof(line), "TEMP: %.1f C", temp);
    SSD1306_DrawString(10, 28, line);
    SSD1306_Flush(&hi2c1);
}
```

## 踩坑记录

1. **屏幕完全不亮但 I2C 有 ACK**：90% 是漏发了 `0x8D, 0x14`（开启内部电荷泵），或者上电延时不够导致第一条命令丢失。
2. **1.3 寸屏幕右侧出现 2 像素宽的雪花竖条**：1.3 寸 OLED 很多用的是 **SH1106**（内部列宽 132 像素），把 `SSD1306_Flush()` 里的列低地址从 `0x00` 改成 `0x02` 就能立刻居中对齐。
3. **屏幕内容上下颠倒或镜像**：调整初始化里的 `0xA0/0xA1`（左右翻转）和 `0xC0/0xC8`（上下翻转）即可。
4. **不要在每次 `DrawPixel` 后立刻刷 I2C**：400kHz I2C 刷一整帧约 25ms，先在 `s_gram` 画完一整帧再统一调用 `SSD1306_Flush()`，画面丝滑不闪屏。
