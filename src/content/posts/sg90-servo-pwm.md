---
title: "STM32 + SG90 / MG996R 舵机控制：50Hz PWM 与平滑角度封装"
description: "模拟舵机 SG90 / MG996R 的 PWM 控制原理、STM32 定时器分频参数计算、角度控制驱动源码以及舵机拉垮单片机电源的避坑方案。"
pubDate: 2026-12-08
tags: ["STM32", "SG90", "MG996R", "舵机", "PWM", "执行器"]
platform: "STM32"
category: "执行器"
difficulty: "入门"
---

做云台、机械臂、智能垃圾桶或转向小车，舵机是最直观的执行器——不用自己写编码器闭环，只要给一根 **50Hz 的 PWM 信号线**，就能让输出轴乖乖转到指定角度并锁住位置。

## 核心参数对比

| 参数项 | SG90（9g 微型舵机） | MG996R（金属齿大扭力舵机） |
|-------|--------------------|--------------------------|
| 工作电压 | 4.8V ~ 6.0V（常用 5V） | 4.8V ~ 7.2V（常用 5V~6V） |
| 堵转电流 | ~500mA | **高达 2.0A ~ 2.5A** |
| 控制信号 | 50Hz PWM（周期 20ms） | 50Hz PWM（周期 20ms） |
| 有效脉宽 | `0.5ms ~ 2.5ms` → `0° ~ 180°` | `0.5ms ~ 2.5ms` → `0° ~ 180°` |

## 硬件接线说明（独立供电 + 共地！）

| 舵机线色（常见两套配色） | 功能 | 接法 |
|------------------------|------|------|
| 红线（中间线） | 电源正极 5V | **外接独立 5V 电源 / DC-DC 输出**（切勿直插 STM32 的 3.3V！） |
| 棕线 / 黑线 | 电源地 | 独立电源负极 **并与 STM32 GND 共地** |
| 橙线 / 黄线 / 白线 | PWM 信号线 | STM32 `PA0` (`TIM2_CH1`) |

```text
独立 5V 电源 (+) ────────────────────► 舵机 VCC (红)
独立 5V 电源 (-) ──┬─────────────────► 舵机 GND (棕/黑)
                  │
STM32F103 GND ────┘ (必须共地!)
STM32F103 PA0 (TIM2_CH1) ────────────► 舵机 PWM (橙/黄)
```

## PWM 定时器参数怎么算最方便？

以 **STM32F103（72MHz 主频）** 为例，让定时器每计数 1 次刚好等于 **1 微秒（1µs）**，算角度就完全不用小数：

- **预分频器 `PSC`**：`72 - 1 = 71` → 计数频率 = `72MHz / 72 = 1MHz`（1 tick = `1µs`）
- **自动重装值 `ARR`**：`20000 - 1 = 19999` → 周期 = `20000µs = 20ms`（精确 `50Hz`）
- **比较值 `CCR` 与角度对应关系**：
  - `0°` → `CCR = 500`（`0.5ms`）
  - `90°` → `CCR = 1500`（`1.5ms`）
  - `180°` → `CCR = 2500`（`2.5ms`）
  - 通用公式：`CCR = 500 + (angle / 180.0f) * 2000`

## STM32 HAL 驱动源码

### servo.h

```c
#ifndef __SERVO_H
#define __SERVO_H

#include "stm32f1xx_hal.h"
#include <stdint.h>

typedef struct {
    TIM_HandleTypeDef *htim;
    uint32_t channel;
    uint16_t min_us;      /* 0° 对应脉宽，默认 500us */
    uint16_t max_us;      /* 180° 对应脉宽，默认 2500us */
    float    max_angle;   /* 最大角度，180° 舵机填 180，270° 舵机填 270 */
    float    cur_angle;
} Servo_t;

void Servo_Init(Servo_t *s, TIM_HandleTypeDef *htim, uint32_t channel, float max_angle);
void Servo_SetPulseUs(Servo_t *s, uint16_t pulse_us);
void Servo_SetAngle(Servo_t *s, float angle);
void Servo_MoveSmooth(Servo_t *s, float target_angle, uint16_t step_delay_ms);

#endif
```

### servo.c

```c
#include "servo.h"

void Servo_Init(Servo_t *s, TIM_HandleTypeDef *htim, uint32_t channel, float max_angle)
{
    s->htim      = htim;
    s->channel   = channel;
    s->min_us    = 500U;
    s->max_us    = 2500U;
    s->max_angle = (max_angle > 0.0f) ? max_angle : 180.0f;
    s->cur_angle = s->max_angle * 0.5f;

    HAL_TIM_PWM_Start(s->htim, s->channel);
    Servo_SetAngle(s, s->cur_angle);   /* 上电回中位 */
}

void Servo_SetPulseUs(Servo_t *s, uint16_t pulse_us)
{
    if (pulse_us < s->min_us) pulse_us = s->min_us;
    if (pulse_us > s->max_us) pulse_us = s->max_us;
    __HAL_TIM_SET_COMPARE(s->htim, s->channel, pulse_us);
}

void Servo_SetAngle(Servo_t *s, float angle)
{
    if (angle < 0.0f) angle = 0.0f;
    if (angle > s->max_angle) angle = s->max_angle;

    float span = (float)(s->max_us - s->min_us);
    uint16_t pulse = (uint16_t)(s->min_us + (angle / s->max_angle) * span + 0.5f);

    s->cur_angle = angle;
    Servo_SetPulseUs(s, pulse);
}

/* 慢速平滑摆动，避免机械臂瞬间甩动拉爆电流 */
void Servo_MoveSmooth(Servo_t *s, float target_angle, uint16_t step_delay_ms)
{
    if (target_angle < 0.0f) target_angle = 0.0f;
    if (target_angle > s->max_angle) target_angle = s->max_angle;

    float step = (target_angle >= s->cur_angle) ? 1.0f : -1.0f;
    while ((step > 0.0f && s->cur_angle < target_angle) ||
           (step < 0.0f && s->cur_angle > target_angle)) {
        float next = s->cur_angle + step;
        if ((step > 0.0f && next > target_angle) || (step < 0.0f && next < target_angle)) {
            next = target_angle;
        }
        Servo_SetAngle(s, next);
        HAL_Delay(step_delay_ms);
    }
}
```

### 最小调用例程

```c
#include "servo.h"

extern TIM_HandleTypeDef htim2;  /* CubeMX 配置：PSC=71, ARR=19999, PWM Generation CH1 */

void app_servo_demo(void)
{
    Servo_t pan;
    Servo_Init(&pan, &htim2, TIM_CHANNEL_1, 180.0f);

    for (;;) {
        Servo_MoveSmooth(&pan, 30.0f, 12);
        HAL_Delay(500);
        Servo_MoveSmooth(&pan, 150.0f, 12);
        HAL_Delay(500);
    }
}
```

## 踩坑记录

1. **舵机一转，单片机就疯狂复位**：舵机启动瞬间电流尖峰很大，从开发板自带的 USB 5V 或 LDO 取电会把供电电压瞬间拉低触发欠压复位！**一定要用独立 5V DC-DC（如 MP1584 / LM2596）给舵机供电，并与单片机共地**。
2. **舵机转到尽头发出滋滋响声、发烫**：廉价舵机的物理限位可能达不到完整的 `500~2500µs`，打到机械死点后电机持续堵转。可以把软件里的 `min_us / max_us` 收紧到 `600 ~ 2400µs` 保护齿轮。
3. **买错成 360° 连续旋转舵机**：360° 舵机不能指定角度！给它 `1500µs` 是停止，小于 `1500µs` 正转调速，大于 `1500µs` 反转调速，下单前看清是 180°/270° 位置舵机还是 360° 连续旋转舵机。
4. **忘记共地导致舵机乱抖**：独立供电时只接了 PWM 信号线没把两个电源的 GND 连起来，PWM 参考电位悬空，舵机会疯狂抽搐。
