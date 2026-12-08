---
title: "STM32 + MPU6050 六轴姿态传感器：原始数据读取与互补滤波"
description: "MPU6050 三轴加速度计 + 三轴陀螺仪使用说明，包含 I2C 寄存器配置、零偏校准、欧拉角互补滤波与 STM32 HAL 完整源码。"
pubDate: 2026-12-08
tags: ["STM32", "MPU6050", "IMU", "传感器", "I2C"]
platform: "STM32"
category: "传感器"
difficulty: "进阶"
---

MPU6050 是入门平衡车、飞控和姿态检测绕不开的一颗经典六轴 IMU（3 轴加速度计 + 3 轴陀螺仪）。很多新手卡在「能读出数但角度飘得飞快」或「读出来全是 0」，其实核心就三件事：**唤醒睡眠位、做开机陀螺仪零偏校准、用互补滤波融合角度**。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 供电电压 | 3.3V ~ 5V（模块自带 LDO） | 芯片裸片 3.3V，GY-521 模块可接 5V |
| 通信接口 | I2C（最高 400kHz） | `AD0=GND` 时地址 `0x68`；`AD0=VCC` 时 `0x69` |
| 加速度量程 | ±2g / ±4g / ±8g / ±16g | 本文示例配 ±2g（16384 LSB/g） |
| 陀螺仪量程 | ±250 / ±500 / ±1000 / ±2000 °/s | 本文示例配 ±2000 °/s（16.4 LSB/(°/s)） |
| 器件 ID | `WHO_AM_I (0x75)` = `0x68` | 初始化先读它确认总线通信正常 |

## 硬件接线说明

| MPU6050 引脚 | 功能说明 | STM32F103 (I2C1) |
|-------------|---------|------------------|
| VCC | 电源输入 (3.3V / 5V) | 3.3V |
| GND | 地线 | GND |
| SCL | I2C 时钟线 | PB6 |
| SDA | I2C 数据线 | PB7 |
| AD0 | 地址选择脚（悬空默认下拉） | GND（地址 `0x68`） |
| INT | 数据就绪中断（可选） | 悬空或接外部中断脚 |

```text
STM32F103C8T6             GY-521 (MPU6050)
   3.3V ────────────────► VCC
   GND  ────────────────► GND & AD0
   PB6  ────────────────► SCL
   PB7  ────────────────► SDA
```

## 关键寄存器速查

| 寄存器地址 | 名称 | 推荐配置值 | 作用说明 |
|-----------|------|-----------|---------|
| `0x6B` | `PWR_MGMT_1` | `0x01` | 解除睡眠模式，切换时钟源为 X 轴 PLL（比内部 RC 更稳） |
| `0x19` | `SMPLRT_DIV` | `0x09` | 采样率分频：1kHz / (1 + 9) = 100Hz |
| `0x1A` | `CONFIG` | `0x03` | 数字低通滤波 DLPF ≈ 44Hz，滤除高频电机振动 |
| `0x1B` | `GYRO_CONFIG` | `0x18` | 陀螺仪满量程 ±2000 °/s |
| `0x1C` | `ACCEL_CONFIG` | `0x00` | 加速度计满量程 ±2g |
| `0x3B` ~ `0x48` | 数据区（连续 14 字节） | 只读 | `AX, AY, AZ, TEMP, GX, GY, GZ` 大端 16 位有符号整数 |
| `0x75` | `WHO_AM_I` | 只读 `0x68` | 器件身份校验 |

## 姿态解算：一阶互补滤波

- **加速度计**算静态倾角不会漂移，但容易受振动/线性加速度干扰：
  - `acc_pitch = atan2(-ax, sqrt(ay*ay + az*az)) * 57.29578f`
  - `acc_roll  = atan2(ay, az) * 57.29578f`
- **陀螺仪**积分短时极平滑、抗振动，但存在温漂，久了会越偏越远。
- **互补滤波**把两者按权重拼在一起（假设周期 `dt = 0.01s`，`alpha = 0.96`）：
  - `pitch = alpha * (pitch + gx_dps * dt) + (1 - alpha) * acc_pitch`
  - `roll  = alpha * (roll  + gy_dps * dt) + (1 - alpha) * acc_roll`

## STM32 HAL 驱动源码

### mpu6050.h

```c
#ifndef __MPU6050_H
#define __MPU6050_H

#include "stm32f1xx_hal.h"
#include <stdint.h>

#define MPU6050_ADDR    (0x68U << 1)

typedef struct {
    float ax, ay, az;      /* 单位：g */
    float gx, gy, gz;      /* 单位：°/s（已扣零偏） */
    float temp;            /* 芯片温度：°C */
    float pitch, roll;     /* 互补滤波后的俯仰角、横滚角（°） */
} MPU6050_Data_t;

typedef struct {
    I2C_HandleTypeDef *hi2c;
    float gyro_bias[3];
    float pitch;
    float roll;
} MPU6050_Handle_t;

HAL_StatusTypeDef MPU6050_Init(MPU6050_Handle_t *dev, I2C_HandleTypeDef *hi2c);
HAL_StatusTypeDef MPU6050_CalibrateGyro(MPU6050_Handle_t *dev, uint16_t samples);
HAL_StatusTypeDef MPU6050_Update(MPU6050_Handle_t *dev, float dt_sec, MPU6050_Data_t *out);

#endif
```

### mpu6050.c

```c
#include "mpu6050.h"
#include <math.h>

#define REG_SMPLRT_DIV    0x19U
#define REG_CONFIG        0x1AU
#define REG_GYRO_CONFIG   0x1BU
#define REG_ACCEL_CONFIG  0x1CU
#define REG_ACCEL_XOUT_H  0x3BU
#define REG_PWR_MGMT_1    0x6BU
#define REG_WHO_AM_I      0x75U

#define ACCEL_SENS_2G     16384.0f
#define GYRO_SENS_2000    16.4f
#define RAD_TO_DEG        57.2957795f

static HAL_StatusTypeDef write_reg(MPU6050_Handle_t *dev, uint8_t reg, uint8_t val)
{
    return HAL_I2C_Mem_Write(dev->hi2c, MPU6050_ADDR, reg, I2C_MEMADD_SIZE_8BIT, &val, 1, 50);
}

static HAL_StatusTypeDef read_regs(MPU6050_Handle_t *dev, uint8_t reg, uint8_t *buf, uint16_t len)
{
    return HAL_I2C_Mem_Read(dev->hi2c, MPU6050_ADDR, reg, I2C_MEMADD_SIZE_8BIT, buf, len, 50);
}

HAL_StatusTypeDef MPU6050_Init(MPU6050_Handle_t *dev, I2C_HandleTypeDef *hi2c)
{
    uint8_t id = 0;
    dev->hi2c = hi2c;
    dev->gyro_bias[0] = dev->gyro_bias[1] = dev->gyro_bias[2] = 0.0f;
    dev->pitch = dev->roll = 0.0f;

    if (read_regs(dev, REG_WHO_AM_I, &id, 1) != HAL_OK || id != 0x68U) {
        return HAL_ERROR;
    }

    /* 复位后唤醒，选 X 轴 PLL 作为时钟 */
    if (write_reg(dev, REG_PWR_MGMT_1, 0x80U) != HAL_OK) return HAL_ERROR;
    HAL_Delay(100);
    if (write_reg(dev, REG_PWR_MGMT_1, 0x01U) != HAL_OK) return HAL_ERROR;
    if (write_reg(dev, REG_SMPLRT_DIV, 0x09U) != HAL_OK) return HAL_ERROR;  /* 100Hz */
    if (write_reg(dev, REG_CONFIG,     0x03U) != HAL_OK) return HAL_ERROR;  /* DLPF 44Hz */
    if (write_reg(dev, REG_GYRO_CONFIG,  0x18U) != HAL_OK) return HAL_ERROR;/* ±2000°/s */
    if (write_reg(dev, REG_ACCEL_CONFIG, 0x00U) != HAL_OK) return HAL_ERROR;/* ±2g */

    return HAL_OK;
}

/* 上电静止状态下采集 N 次求陀螺仪零偏 */
HAL_StatusTypeDef MPU6050_CalibrateGyro(MPU6050_Handle_t *dev, uint16_t samples)
{
    uint8_t raw[6];
    int32_t sum[3] = { 0, 0, 0 };

    for (uint16_t i = 0; i < samples; i++) {
        if (read_regs(dev, 0x43U, raw, 6) != HAL_OK) return HAL_ERROR;
        sum[0] += (int16_t)((raw[0] << 8) | raw[1]);
        sum[1] += (int16_t)((raw[2] << 8) | raw[3]);
        sum[2] += (int16_t)((raw[4] << 8) | raw[5]);
        HAL_Delay(5);
    }

    for (int i = 0; i < 3; i++) {
        dev->gyro_bias[i] = ((float)sum[i] / (float)samples) / GYRO_SENS_2000;
    }
    return HAL_OK;
}

HAL_StatusTypeDef MPU6050_Update(MPU6050_Handle_t *dev, float dt_sec, MPU6050_Data_t *out)
{
    uint8_t buf[14];
    if (read_regs(dev, REG_ACCEL_XOUT_H, buf, 14) != HAL_OK) {
        return HAL_ERROR;
    }

    int16_t rax = (int16_t)((buf[0]  << 8) | buf[1]);
    int16_t ray = (int16_t)((buf[2]  << 8) | buf[3]);
    int16_t raz = (int16_t)((buf[4]  << 8) | buf[5]);
    int16_t rtp = (int16_t)((buf[6]  << 8) | buf[7]);
    int16_t rgx = (int16_t)((buf[8]  << 8) | buf[9]);
    int16_t rgy = (int16_t)((buf[10] << 8) | buf[11]);
    int16_t rgz = (int16_t)((buf[12] << 8) | buf[13]);

    out->ax   = (float)rax / ACCEL_SENS_2G;
    out->ay   = (float)ray / ACCEL_SENS_2G;
    out->az   = (float)raz / ACCEL_SENS_2G;
    out->temp = (float)rtp / 340.0f + 36.53f;
    out->gx   = (float)rgx / GYRO_SENS_2000 - dev->gyro_bias[0];
    out->gy   = (float)rgy / GYRO_SENS_2000 - dev->gyro_bias[1];
    out->gz   = (float)rgz / GYRO_SENS_2000 - dev->gyro_bias[2];

    float acc_roll  = atan2f(out->ay, out->az) * RAD_TO_DEG;
    float acc_pitch = atan2f(-out->ax, sqrtf(out->ay * out->ay + out->az * out->az)) * RAD_TO_DEG;

    const float alpha = 0.96f;
    dev->roll  = alpha * (dev->roll  + out->gx * dt_sec) + (1.0f - alpha) * acc_roll;
    dev->pitch = alpha * (dev->pitch + out->gy * dt_sec) + (1.0f - alpha) * acc_pitch;

    out->roll  = dev->roll;
    out->pitch = dev->pitch;
    return HAL_OK;
}
```

### 最小调用例程

```c
#include "mpu6050.h"
#include <stdio.h>

extern I2C_HandleTypeDef hi2c1;

void app_mpu6050_demo(void)
{
    MPU6050_Handle_t imu;
    MPU6050_Data_t d;

    if (MPU6050_Init(&imu, &hi2c1) != HAL_OK) {
        printf("MPU6050 not found!\r\n");
        return;
    }

    printf("Calibrating gyro, keep board still...\r\n");
    MPU6050_CalibrateGyro(&imu, 200);

    uint32_t last = HAL_GetTick();
    for (;;) {
        uint32_t now = HAL_GetTick();
        if (now - last >= 10U) {  /* 100Hz 固定步长更新 */
            float dt = (float)(now - last) / 1000.0f;
            last = now;
            if (MPU6050_Update(&imu, dt, &d) == HAL_OK) {
                printf("Pitch: %6.2f  Roll: %6.2f  Temp: %.1f C\r\n",
                       d.pitch, d.roll, d.temp);
            }
        }
    }
}
```

## 踩坑记录

1. **上电默认处于睡眠模式**：`PWR_MGMT_1 (0x6B)` 复位默认值是 `0x40`（`SLEEP = 1`），不写 `0x00` 或 `0x01` 唤醒，读出来所有轴永远是 0。
2. **必须一次性连续读 14 字节**：分开发 6 次 I2C 读高/低字节会导致高字节是上一帧、低字节是下一帧的撕裂数据；从 `0x3B` 一次性突发读 14 字节可以锁存同一时刻的采样值。
3. **没有磁力计无法消除偏航角（Yaw）漂移**：MPU6050 只有 6 轴，Pitch 和 Roll 能靠重力加速度校正，Yaw 只能靠陀螺仪 Z 轴积分，长时间一定会慢漂；需要绝对航向角请换带磁力计的 9 轴模块（如 ICM-20948 / HMC5883L）。
4. **某些国产兼容片 `WHO_AM_I` 返回 `0x70` 或 `0x98`**：遇到淘宝廉价板初始化卡在 ID 校验时，先打印出实际读到的 `id` 确认芯片型号。
