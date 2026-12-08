---
title: "ESP32 + INA219 功率检测模块：电压/电流/功率高精度采样"
description: "I2C 双向直流电流与功率检测芯片 INA219 使用说明，包含高端采样接线、0.1Ω 分流电阻校准值推导、ESP32/Arduino 例程与烧片防护。"
pubDate: 2026-12-08
tags: ["ESP32", "INA219", "电源", "电流检测", "I2C"]
platform: "ESP32"
category: "电源"
difficulty: "进阶"
---

做电池供电系统、USB 功率计或电机堵转保护时，用单片机自带 ADC 接采样电阻往往既要搭运放又要校准零点，麻烦得很。**INA219** 直接把 12 位 ADC、可编程增益放大器和硬件乘法器塞进一颗 I2C 芯片里，2 根线就能同时读出**负载电压、电流和实时功率**。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 芯片供电（VCC） | 3.0V ~ 5.5V | 与 MCU 逻辑电平一致（ESP32 接 3.3V） |
| 被测总线电压 | 0V ~ 26V | 支持高端采样（串在电源正极） |
| 常见模块分流电阻 | `R_shunt = 0.1Ω`（丝印 `R100`） | 最大连续测流约 ±3.2A（满量程分流压降 ±320mV） |
| I2C 地址 | 默认 `0x40` | 通过模块背面 `A0 / A1` 焊盘可配 16 个地址（`0x40`~`0x4F`） |

## 硬件接线说明（高端串联采样）

INA219 必须**串联在被测负载的正极回路**上，同时模块 GND 与被测电源 GND 必须**共地**：

| INA219 引脚 | 连接目标 | 说明 |
|------------|---------|------|
| VCC | ESP32 `3.3V` | 芯片数字供电 |
| GND | ESP32 `GND` + 被测电源负极 | **必须共地** |
| SCL | ESP32 `GPIO22` | I2C 时钟 |
| SDA | ESP32 `GPIO21` | I2C 数据 |
| VIN+ | 被测电源正极（如 12V / 5V） | 电流流入端 |
| VIN- | 负载正极（如电机/开发板正极） | 电流流出端 |

```text
  被测电源 (+) ──────► [ VIN+  INA219  VIN- ] ──────► 负载 (+)
                            │   R100   │                │
  被测电源 (-) ─────────────┴─── GND ──┴────────────────┘
                                 │
  ESP32 (3.3V/GND/SDA/SCL) ──────┘
```

## 寄存器与校准公式（不靠黑盒库也能看懂）

| 寄存器 | 地址 | 换算方式 |
|-------|------|---------|
| `CONFIG` | `0x00` | 配置量程（32V / ±320mV）、12 位 ADC 采样平均次数、连续测量模式（典型值 `0x399F`） |
| `SHUNT_V` | `0x01` | 有符号 16 位，`LSB = 10µV`（即 `raw * 0.01 mV`） |
| `BUS_V` | `0x02` | **右移 3 位**后乘 `4mV`：`V_bus = (raw >> 3) * 0.004 V` |
| `POWER` | `0x03` | `P(mW) = raw * 20 * Current_LSB` |
| `CURRENT` | `0x04` | `I(mA) = raw * Current_LSB`（必须先写 `CALIBRATION` 否则恒为 0） |
| `CALIBRATION` | `0x05` | 校准寄存器：`Cal = trunc(0.04096 / (Current_LSB * R_shunt))` |

对于最常见的 `R_shunt = 0.1Ω`、目标量程 `3.2A`：
- 取 `Current_LSB = 100µA = 0.0001A`（0.1mA/bit）
- 计算 `Cal = floor(0.04096 / (0.0001 × 0.1)) = 4096 = 0x1000`
- 此时读出 `CURRENT` 寄存器直接除以 10 就是毫安（mA），`POWER` 寄存器乘 2 就是毫瓦（mW）！

## ESP32（Arduino）零依赖直接驱动源码

不依赖任何第三方库，只用内置 `Wire.h`，方便直接移植到 STM32 或 MicroPython：

```cpp
#include <Arduino.h>
#include <Wire.h>

static constexpr uint8_t  INA219_ADDR      = 0x40;
static constexpr uint8_t  REG_CONFIG       = 0x00;
static constexpr uint8_t  REG_SHUNT_V      = 0x01;
static constexpr uint8_t  REG_BUS_V        = 0x02;
static constexpr uint8_t  REG_POWER        = 0x03;
static constexpr uint8_t  REG_CURRENT      = 0x04;
static constexpr uint8_t  REG_CALIBRATION  = 0x05;

/* 针对 R100 (0.1Ω) 模块：Current_LSB = 0.1mA, Power_LSB = 2mW */
static constexpr uint16_t INA219_CAL_32V_2A = 4096;

struct PowerSample {
    float bus_v;      // 负载电压 (V)
    float shunt_mv;   // 分流电阻压降 (mV)
    float current_ma; // 电流 (mA)
    float power_mw;   // 功率 (mW)
};

static bool ina219WriteReg(uint8_t reg, uint16_t value) {
    Wire.beginTransmission(INA219_ADDR);
    Wire.write(reg);
    Wire.write((uint8_t)(value >> 8));
    Wire.write((uint8_t)(value & 0xFF));
    return Wire.endTransmission() == 0;
}

static bool ina219ReadReg(uint8_t reg, uint16_t &out) {
    Wire.beginTransmission(INA219_ADDR);
    Wire.write(reg);
    if (Wire.endTransmission(false) != 0) return false;

    if (Wire.requestFrom(INA219_ADDR, (uint8_t)2) != 2) return false;
    out = ((uint16_t)Wire.read() << 8) | Wire.read();
    return true;
}

bool ina219Init() {
    /* 0x399F = 32V 量程 | PGA /8 (±320mV) | 12-bit 连续采样 Shunt + Bus */
    if (!ina219WriteReg(REG_CALIBRATION, INA219_CAL_32V_2A)) return false;
    if (!ina219WriteReg(REG_CONFIG, 0x399F)) return false;
    return true;
}

bool ina219Read(PowerSample &s) {
    uint16_t raw_shunt = 0, raw_bus = 0, raw_curr = 0, raw_pwr = 0;

    if (!ina219ReadReg(REG_SHUNT_V, raw_shunt)) return false;
    if (!ina219ReadReg(REG_BUS_V,   raw_bus))   return false;
    if (!ina219ReadReg(REG_CURRENT, raw_curr))  return false;
    if (!ina219ReadReg(REG_POWER,   raw_pwr))   return false;

    s.shunt_mv   = (int16_t)raw_shunt * 0.01f;
    s.bus_v      = (raw_bus >> 3) * 0.004f;
    s.current_ma = (int16_t)raw_curr * 0.1f;
    s.power_mw   = raw_pwr * 2.0f;
    return true;
}

void setup() {
    Serial.begin(115200);
    Wire.begin(21, 22);  // ESP32 SDA=21, SCL=22

    if (!ina219Init()) {
        Serial.println("INA219 init failed! Check I2C wiring & address.");
        while (true) delay(1000);
    }
    Serial.println("INA219 ready.");
}

void loop() {
    PowerSample p;
    if (ina219Read(p)) {
        Serial.printf("Bus: %6.3f V | Shunt: %6.2f mV | Curr: %7.1f mA | Power: %7.1f mW\r\n",
                      p.bus_v, p.shunt_mv, p.current_ma, p.power_mw);
    } else {
        Serial.println("INA219 read error!");
    }
    delay(500);
}
```

## 踩坑记录

1. **电流和功率永远读出 0，但电压正常**：忘记写 `REG_CALIBRATION (0x05)`，或者掉电复位后没重新写入；芯片上电时校准寄存器默认是 0，不写它内部乘法器永远输出 0。
2. **千万不要把 `VIN+` 和 `VIN-` 直接并到电源正负极上**：`VIN+` 与 `VIN-` 之间仅隔着一颗 **0.1Ω 电阻**，并联接电源等于直接短路！一定是串联在正极回路里。
3. **测大电流时模块发热严重**：`0.1Ω` 在 3A 电流下功耗高达 `I²R = 0.9W`，普通 1206 贴片采样电阻会非常烫；持续电流超过 2A 建议更换 `0.02Ω`（R020）大功率合金电阻，并按公式同步重算 `Cal`。
4. **忘记共地导致总线电压飘忽不定**：即使被测电路用的是独立 12V 电池，也必须把电池负极和 ESP32 的 GND 连起来。
