---
title: "STM32 + TB6612FNG 双路直流电机驱动：真值表、PWM 调速与布线"
description: "比 L298N 效率高得多的双路 MOSFET 电机驱动模块 TB6612FNG 使用指南，含完整引脚说明、正反转/刹车真值表与 STM32 双轮差速控制例程。"
pubDate: 2026-12-08
tags: ["STM32", "TB6612FNG", "电机驱动", "PWM", "执行器"]
platform: "STM32"
category: "执行器"
difficulty: "入门"
---

还在用又大又烫的 L298N 驱动智能小车？L298N 内部是老式三极管，单通道压降高达 2V 以上，发热全变成电费浪费了。**TB6612FNG** 内部采用 MOSFET H 桥，体积只有指甲盖大小、压降极低、几乎不用散热片，可以直接驱动两路直流有刷电机（如常见的 12V JGB37-520 或 TT 减速电机）。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 电机驱动电源 `VM` | 4.5V ~ 13.5V（极限 15V） | 接 2S/3S 航模锂电池（7.4V~12.6V） |
| 逻辑供电 `VCC` | 2.7V ~ 5.5V | 接 STM32 的 3.3V |
| 驱动电流（单通道） | 持续 1.2A / 峰值 3.2A | 驱动普通智能车减速电机绰绰有余 |
| PWM 输入频率 | 最高 100kHz | 推荐 **10kHz ~ 20kHz**（避开人耳听觉，电机无啸叫） |

## 硬件接线说明

| TB6612FNG 引脚 | 功能说明 | STM32F103 接法 |
|---------------|---------|---------------|
| `VM` | 电机动力电源正极（如 12V） | 锂电池正极（**严禁接 MCU 的 3.3V/5V**） |
| `VCC` | 逻辑芯片供电 | STM32 `3.3V` |
| `GND` | 电源地（模块上有 3 个 GND，内部相通） | 电池负极 + STM32 `GND` 共地 |
| `STBY` | 待机控制（**必须拉高才工作！**） | 接 `3.3V` 或普通 GPIO 输出高电平 |
| `PWMA` / `PWMB` | A/B 路调速 PWM | `PA6 (TIM3_CH1)` / `PA7 (TIM3_CH2)` |
| `AIN1`, `AIN2` | A 路方向控制 | `PB0`, `PB1` |
| `BIN1`, `BIN2` | B 路方向控制 | `PB10`, `PB11` |
| `AO1`, `AO2` | A 路电机输出 | 左轮电机两根动力线 |
| `BO1`, `BO2` | B 路电机输出 | 右轮电机两根动力线 |

## 逻辑控制真值表

| `STBY` | `IN1` | `IN2` | `PWM` | 电机状态 |
|--------|-------|-------|-------|---------|
| `0` | 任意 | 任意 | 任意 | **待机（高阻态，全部关闭）** |
| `1` | `1` | `0` | PWM | **正转**（占空比控制转速） |
| `1` | `0` | `1` | PWM | **反转**（占空比控制转速） |
| `1` | `1` | `1` | 任意 | **短路刹车（快速急停）** |
| `1` | `0` | `0` | 任意 | **自由滑行（惯性停转）** |

## STM32 HAL 双路电机驱动源码

假定 `TIM3` 配置为 **10kHz PWM**：72MHz 主频下设 `PSC = 7 - 1`（或 `PSC = 71, ARR = 99` 得 10kHz，占空比 `0~100` 更直观；若需要更细的调速分辨率可设 `PSC = 7 - 1, ARR = 999`，占空比 `0~1000`，下文按 `0~1000` 编写，支持 `-1000 ~ +1000` 带符号速度输入）。

### tb6612.h

```c
#ifndef __TB6612_H
#define __TB6612_H

#include "stm32f1xx_hal.h"
#include <stdint.h>

#define MOTOR_PWM_MAX   1000    /* 对应 TIM3 ARR = 999 */

typedef struct {
    TIM_HandleTypeDef *htim;
    uint32_t           channel;
    GPIO_TypeDef      *in1_port;
    uint16_t           in1_pin;
    GPIO_TypeDef      *in2_port;
    uint16_t           in2_pin;
} TB6612_Channel_t;

void TB6612_Init(TB6612_Channel_t *ch);
/* speed 范围：-1000 ~ +1000；正数正转，负数反转，0 自由滑行 */
void TB6612_SetSpeed(TB6612_Channel_t *ch, int16_t speed);
void TB6612_Brake(TB6612_Channel_t *ch);

#endif
```

### tb6612.c

```c
#include "tb6612.h"

void TB6612_Init(TB6612_Channel_t *ch)
{
    HAL_GPIO_WritePin(ch->in1_port, ch->in1_pin, GPIO_PIN_RESET);
    HAL_GPIO_WritePin(ch->in2_port, ch->in2_pin, GPIO_PIN_RESET);
    __HAL_TIM_SET_COMPARE(ch->htim, ch->channel, 0);
    HAL_TIM_PWM_Start(ch->htim, ch->channel);
}

void TB6612_SetSpeed(TB6612_Channel_t *ch, int16_t speed)
{
    if (speed > MOTOR_PWM_MAX)  speed = MOTOR_PWM_MAX;
    if (speed < -MOTOR_PWM_MAX) speed = -MOTOR_PWM_MAX;

    if (speed > 0) {
        HAL_GPIO_WritePin(ch->in1_port, ch->in1_pin, GPIO_PIN_SET);
        HAL_GPIO_WritePin(ch->in2_port, ch->in2_pin, GPIO_PIN_RESET);
        __HAL_TIM_SET_COMPARE(ch->htim, ch->channel, (uint16_t)speed);
    } else if (speed < 0) {
        HAL_GPIO_WritePin(ch->in1_port, ch->in1_pin, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(ch->in2_port, ch->in2_pin, GPIO_PIN_SET);
        __HAL_TIM_SET_COMPARE(ch->htim, ch->channel, (uint16_t)(-speed));
    } else {
        /* 自由滑行停止 */
        HAL_GPIO_WritePin(ch->in1_port, ch->in1_pin, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(ch->in2_port, ch->in2_pin, GPIO_PIN_RESET);
        __HAL_TIM_SET_COMPARE(ch->htim, ch->channel, 0);
    }
}

void TB6612_Brake(TB6612_Channel_t *ch)
{
    HAL_GPIO_WritePin(ch->in1_port, ch->in1_pin, GPIO_PIN_SET);
    HAL_GPIO_WritePin(ch->in2_port, ch->in2_pin, GPIO_PIN_SET);
    __HAL_TIM_SET_COMPARE(ch->htim, ch->channel, MOTOR_PWM_MAX);
}
```

### 双轮差速最小调用例程

```c
#include "tb6612.h"

extern TIM_HandleTypeDef htim3;  /* PSC=7-1, ARR=1000-1 -> ~10.3kHz PWM */

void app_motor_demo(void)
{
    TB6612_Channel_t left = {
        .htim = &htim3, .channel = TIM_CHANNEL_1,
        .in1_port = GPIOB, .in1_pin = GPIO_PIN_0,
        .in2_port = GPIOB, .in2_pin = GPIO_PIN_1
    };
    TB6612_Channel_t right = {
        .htim = &htim3, .channel = TIM_CHANNEL_2,
        .in1_port = GPIOB, .in1_pin = GPIO_PIN_10,
        .in2_port = GPIOB, .in2_pin = GPIO_PIN_11
    };

    TB6612_Init(&left);
    TB6612_Init(&right);

    for (;;) {
        /* 50% 速度前进 2 秒 */
        TB6612_SetSpeed(&left,  500);
        TB6612_SetSpeed(&right, 500);
        HAL_Delay(2000);

        /* 急停 1 秒 */
        TB6612_Brake(&left);
        TB6612_Brake(&right);
        HAL_Delay(1000);

        /* 原地右转 1 秒 */
        TB6612_SetSpeed(&left,  450);
        TB6612_SetSpeed(&right, -450);
        HAL_Delay(1000);
    }
}
```

## 踩坑记录

1. **接好所有线电机纹丝不动**：90% 是 **`STBY` 引脚悬空了**！TB6612FNG 的 `STBY` 必须接高电平（3.3V）才能退出待机模式。
2. **电机发出刺耳的「滋滋」高频啸叫**：PWM 频率设太低（如 500Hz~2kHz）刚好落在人耳最敏感区间，把定时器频率提高到 **10kHz~20kHz** 立刻安静。
3. **满速正转瞬间切满速反转把芯片烧冒烟**：高速反接会产生巨大的反电动势与倍增电流；软件换向时应先刹车或滑行延时 20~50ms，或在外部 `VM` 端并一颗 **470µF/25V 电解电容**吸收反灌尖峰。
4. **切勿拿杜邦线走 3A 大电流**：动力线（电池 → `VM/GND` → 电机）请用 20AWG~22AWG 硅胶线，细杜邦线压降大且接头容易烧融。
