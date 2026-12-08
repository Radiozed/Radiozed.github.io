---
title: "STM32 + DS18B20 单总线温度传感器：微秒时序与负温处理"
description: "单总线防水温度探头 DS18B20 完整驱动教程，讲解 1-Wire 复位/读写时序、DWT 精准微秒延时、12 位补码负温解析与 STM32 源码。"
pubDate: 2026-12-08
tags: ["STM32", "DS18B20", "温度传感器", "1-Wire", "单总线"]
platform: "STM32"
category: "传感器"
difficulty: "入门"
---

DS18B20 是工业测温和恒温箱项目里最常用的数字温度探头之一，最大的优点是**只需要一根 IO 线**就能通信，还能买到不锈钢防水封装版本。但它对微秒级时序非常敏感，写不好延时函数就会一直读到 `85.0°C` 或 `-0.0625°C`。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 供电电压 | 3.0V ~ 5.5V | 推荐外部 3.3V 独立供电（不建议寄生供电） |
| 通信协议 | 1-Wire 单总线 | 开漏输出 + 外部 4.7kΩ 上拉电阻 |
| 测温范围 / 精度 | -55°C ~ +125°C / ±0.5°C（-10~85°C） | 默认 12 位分辨率，步进 `0.0625°C` |
| 12 位转换时间 | 最大 750ms | 发完 `0x44` 后等待转换完成再读 |

## 硬件接线说明

| DS18B20 引脚 / 线色（防水探头） | 功能 | STM32F103 接法 |
|-------------------------------|------|---------------|
| VDD（红线） | 电源 3.3V | 3.3V |
| DQ（黄/白线） | 单总线数据 | PA4（**必须接 4.7kΩ 上拉到 3.3V**） |
| GND（黑线） | 地线 | GND |

```text
STM32F103C8T6               DS18B20
   3.3V ────┬─────────────► VDD (红)
            └─ 4.7kΩ ─┐
   PA4  ──────────────┴───► DQ  (黄)
   GND  ──────────────────► GND (黑)
```

> **TO-92 封装认脚口诀**：平面朝向自己、引脚朝下，从左到右依次是 **GND、DQ、VDD**。接反电源几秒钟就会烫手烧毁！

## 1-Wire 核心时序要求

| 操作 | 主机动作 | 关键时间窗口 |
|------|---------|-------------|
| 复位与存在检测 | 拉低 DQ `480~960µs` → 释放总线 → `60~75µs` 后采样 DQ | 采到 `0` 表示有设备应答，随后等够 `480µs` |
| 写 `1` | 拉低 `1~15µs` → 释放总线至整个时隙结束 | 总时隙 ≥ `60µs` |
| 写 `0` | 拉低 `60~120µs` → 释放总线 | 两次写之间至少 `1µs` 恢复 |
| 读 1 位 | 拉低 `1~3µs` → 释放总线 → **在 `15µs` 内采样** | 总时隙 ≥ `60µs` |

### 常用 ROM / 功能命令（单设备挂载）

1. 复位 → 发 `0xCC`（Skip ROM，跳过 64 位地址匹配）→ 发 `0x44`（启动温度转换）。
2. 等待转换完成（12 位精度需 750ms，也可以在主循环里非阻塞定时 800ms 后再读）。
3. 复位 → 发 `0xCC` → 发 `0xBE`（读取暂存器 Scratchpad 前 2 字节 `LSB`、`MSB`）。
4. 拼成 `int16_t raw = (int16_t)((msb << 8) | lsb)`；因为芯片直接输出**二进制补码**，正负温度都能直接一行算出来：`temp = (float)raw * 0.0625f`！

## STM32 HAL 驱动源码（DWT 精准微秒延时）

用 Cortex-M3 内核自带的 `DWT->CYCCNT` 周期计数器实现微秒延时，不受编译器优化等级影响，也不占用通用定时器。

### ds18b20.h

```c
#ifndef __DS18B20_H
#define __DS18B20_H

#include "stm32f1xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define DS18B20_PORT    GPIOA
#define DS18B20_PIN     GPIO_PIN_4

void DS18B20_DWT_Init(void);
bool DS18B20_Init(void);
bool DS18B20_StartConvert(void);
bool DS18B20_ReadTemperature(float *temp_c);

#endif
```

### ds18b20.c

```c
#include "ds18b20.h"

#define DQ_LOW()    HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_RESET)
#define DQ_HIGH()   HAL_GPIO_WritePin(DS18B20_PORT, DS18B20_PIN, GPIO_PIN_SET)
#define DQ_READ()   HAL_GPIO_ReadPin(DS18B20_PORT, DS18B20_PIN)

void DS18B20_DWT_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}

static void delay_us(uint32_t us)
{
    uint32_t start = DWT->CYCCNT;
    uint32_t ticks = us * (HAL_RCC_GetHCLKFreq() / 1000000U);
    while ((DWT->CYCCNT - start) < ticks) {
        __NOP();
    }
}

/* 开漏输出模式：拉高时等效高阻态，由外部 4.7kΩ 上拉，无需反复切换输入/输出方向 */
static void dq_gpio_init(void)
{
    GPIO_InitTypeDef gpio = { 0 };
    __HAL_RCC_GPIOA_CLK_ENABLE();
    gpio.Pin   = DS18B20_PIN;
    gpio.Mode  = GPIO_MODE_OUTPUT_OD;
    gpio.Pull  = GPIO_NOPULL;
    gpio.Speed = GPIO_SPEED_FREQ_HIGH;
    HAL_GPIO_Init(DS18B20_PORT, &gpio);
    DQ_HIGH();
}

static bool ds18b20_reset(void)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();

    DQ_LOW();
    delay_us(500);
    DQ_HIGH();
    delay_us(70);
    bool present = (DQ_READ() == GPIO_PIN_RESET);
    delay_us(410);

    if (!primask) __enable_irq();
    return present;
}

static void ds18b20_write_byte(uint8_t byte)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();

    for (uint8_t i = 0; i < 8; i++) {
        DQ_LOW();
        if (byte & 0x01U) {
            delay_us(5);
            DQ_HIGH();
            delay_us(60);
        } else {
            delay_us(65);
            DQ_HIGH();
            delay_us(5);
        }
        byte >>= 1;
    }

    if (!primask) __enable_irq();
}

static uint8_t ds18b20_read_byte(void)
{
    uint8_t value = 0;
    uint32_t primask = __get_PRIMASK();
    __disable_irq();

    for (uint8_t i = 0; i < 8; i++) {
        value >>= 1;
        DQ_LOW();
        delay_us(2);
        DQ_HIGH();
        delay_us(10);   /* 落在 15us 采样窗口内 */
        if (DQ_READ() == GPIO_PIN_SET) {
            value |= 0x80U;
        }
        delay_us(55);
    }

    if (!primask) __enable_irq();
    return value;
}

bool DS18B20_Init(void)
{
    DS18B20_DWT_Init();
    dq_gpio_init();
    return ds18b20_reset();
}

bool DS18B20_StartConvert(void)
{
    if (!ds18b20_reset()) return false;
    ds18b20_write_byte(0xCCU);  /* Skip ROM */
    ds18b20_write_byte(0x44U);  /* Convert T */
    return true;
}

bool DS18B20_ReadTemperature(float *temp_c)
{
    if (!ds18b20_reset()) return false;
    ds18b20_write_byte(0xCCU);  /* Skip ROM */
    ds18b20_write_byte(0xBEU);  /* Read Scratchpad */

    uint8_t lsb = ds18b20_read_byte();
    uint8_t msb = ds18b20_read_byte();

    /* 直接强转为有符号 16 位整数，自动兼容正负温度补码 */
    int16_t raw = (int16_t)(((uint16_t)msb << 8) | lsb);
    *temp_c = (float)raw * 0.0625f;
    return true;
}
```

### 最小调用例程

```c
#include "ds18b20.h"
#include <stdio.h>

void app_ds18b20_demo(void)
{
    float temp = 0.0f;

    if (!DS18B20_Init()) {
        printf("DS18B20 not detected! Check 4.7k pull-up.\r\n");
        return;
    }

    /* 先丢弃上电后的第一次 85.0°C 默认值 */
    DS18B20_StartConvert();
    HAL_Delay(750);
    DS18B20_ReadTemperature(&temp);

    for (;;) {
        DS18B20_StartConvert();
        HAL_Delay(800);
        if (DS18B20_ReadTemperature(&temp)) {
            printf("DS18B20: %.2f C\r\n", temp);
        }
    }
}
```

## 踩坑记录

1. **一直读到 `85.0°C`**：`85.0°C` 是 DS18B20 上电复位后的寄存器默认值，说明你发完 `0x44` 后没等够 750ms 就去读了，或者根本没发 `0x44`。
2. **一直读到 `-0.0625°C`（`0xFFFF`）**：DQ 总线全程高电平，检查器件是否接反、4.7kΩ 上拉是否漏焊，或者 `delay_us` 没初始化 `DWT`。
3. **开了串口/定时器中断后偶发读错**：读位采样窗口只有 15µs，在 `reset / write_byte / read_byte` 里短暂关中断（`__disable_irq()`）能彻底杜绝时序被打断。
4. **用开漏输出 `GPIO_MODE_OUTPUT_OD` 更干净**：不需要在读写之间频繁调用 `HAL_GPIO_Init` 切方向，代码简洁且速度更快。
