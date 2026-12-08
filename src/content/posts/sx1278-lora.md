---
title: "ESP32 + SX1278 LoRa 433MHz 无线模块：SPI 寄存器配置与双机收发"
description: "433MHz 远距离无线模块 SX1278（Ra-02）深度使用指南，详解 SPI 接线、扩频因子/带宽/同步字参数匹配、发送与中断接收完整例程及射频避坑。"
pubDate: 2026-12-08
tags: ["ESP32", "SX1278", "LoRa", "无线", "SPI", "通信"]
platform: "ESP32"
category: "通信"
difficulty: "硬核"
---

如果 WiFi 穿两堵墙就断、蓝牙出了房间就没信号，但你需要几百米甚至几公里外的传感器回传少量数据，**SX1278（433MHz LoRa）** 是性价比极高的选择。常见的安信可 **Ra-02** 模块就是把 SX1278、晶振和匹配电路封装好的最小射频模块。

> **上电前第一条铁律**：**必须先焊好或拧上 433MHz 天线再发射！** 空载满功率（+17/+20dBm）发射时，射频能量全反射回功放管，很容易把 PA 级直接打坏。

## 核心参数一览

| 参数项 | 规格 | 说明 |
|-------|------|------|
| 供电电压 | 1.8V ~ 3.7V（推荐 3.3V） | **发射瞬间峰值电流约 120mA**，电源一定要稳 |
| 工作频段 | 410 ~ 525 MHz（常用 433MHz） | 两端频率必须完全一致 |
| 通信接口 | SPI Mode 0 + RST + DIO0 | 读 `RegVersion (0x42)` 正常返回 `0x12` |
| 链路预算 | 最高约 148dB | 城市空旷 1~3km，视距开阔可达 5km+ |

## 硬件接线说明（ESP32 VSPI ↔ Ra-02 / SX1278）

| SX1278 (Ra-02) 引脚 | 功能说明 | ESP32 引脚 |
|--------------------|---------|-----------|
| 3.3V | 3.3V 电源（建议并 100µF + 0.1µF 电容） | 3.3V |
| GND | 地线（模块多个 GND 尽量全接地） | GND |
| NSS (CS) | SPI 片选 | GPIO5 |
| SCK | SPI 时钟 | GPIO18 |
| MISO | SPI 主入从出 | GPIO19 |
| MOSI | SPI 主出从入 | GPIO23 |
| RST | 硬件复位（低有效） | GPIO14 |
| DIO0 | 收发完成中断信号（RxDone / TxDone） | GPIO26 |

```text
ESP32 (VSPI)              SX1278 / Ra-02
   3.3V  ────┬──────────► 3.3V
             └─ 100µF ──► GND
   GPIO5  ──────────────► NSS (CS)
   GPIO18 ──────────────► SCK
   GPIO19 ◄─────────────  MISO
   GPIO23 ──────────────► MOSI
   GPIO14 ──────────────► RST
   GPIO26 ◄─────────────  DIO0 (中断)
```

## 收发两端必须完全一致的 5 个射频参数

LoRa 收不到包，80% 是收发两边的空口参数没对齐：

| 参数 | 本文推荐值 | 影响 |
|------|-----------|------|
| 载波频率（Freq） | `433.0 MHz` | 必须一致 |
| 带宽（BW） | `125 kHz` | 越窄距离越远，但对晶振温漂越敏感 |
| 扩频因子（SF） | `SF9`（范围 7~12） | 每加 1 档距离更远、灵敏度 +2.5dB，但空中耗时翻倍 |
| 编码率（CR） | `4/5` | 抗干扰纠错比例 |
| 同步字（SyncWord） | `0x34`（或自定义如 `0x12`） | 同步字不同会自动过滤掉对方数据包 |

## 底层 SPI 寄存器直接驱动（ESP32 Arduino）

下面的代码直接操作 SX1278 寄存器，不依赖封装库，可以清楚看到切入 LoRa 模式、设频率、写 FIFO、清 IRQ 标志的完整流程。通过顶部 `#define NODE_IS_TX` 在两块板子间切换发送端 / 接收端。

```cpp
#include <Arduino.h>
#include <SPI.h>

/* 1 = 发送端（TX），0 = 接收端（RX） */
#define NODE_IS_TX    1

static constexpr int PIN_CS   = 5;
static constexpr int PIN_RST  = 14;
static constexpr int PIN_DIO0 = 26;

/* SX1278 核心寄存器地址 */
static constexpr uint8_t REG_FIFO                 = 0x00;
static constexpr uint8_t REG_OP_MODE              = 0x01;
static constexpr uint8_t REG_FRF_MSB              = 0x06;
static constexpr uint8_t REG_FRF_MID              = 0x07;
static constexpr uint8_t REG_FRF_LSB              = 0x08;
static constexpr uint8_t REG_PA_CONFIG            = 0x09;
static constexpr uint8_t REG_FIFO_ADDR_PTR        = 0x0D;
static constexpr uint8_t REG_FIFO_TX_BASE_ADDR    = 0x0E;
static constexpr uint8_t REG_FIFO_RX_BASE_ADDR    = 0x0F;
static constexpr uint8_t REG_FIFO_RX_CURRENT_ADDR = 0x10;
static constexpr uint8_t REG_IRQ_FLAGS            = 0x12;
static constexpr uint8_t REG_RX_NB_BYTES          = 0x13;
static constexpr uint8_t REG_PKT_SNR_VALUE        = 0x19;
static constexpr uint8_t REG_PKT_RSSI_VALUE       = 0x1A;
static constexpr uint8_t REG_MODEM_CONFIG_1       = 0x1D;
static constexpr uint8_t REG_MODEM_CONFIG_2       = 0x1E;
static constexpr uint8_t REG_PAYLOAD_LENGTH       = 0x22;
static constexpr uint8_t REG_SYNC_WORD            = 0x39;
static constexpr uint8_t REG_DIO_MAPPING_1        = 0x40;
static constexpr uint8_t REG_VERSION              = 0x42;

/* 工作模式（Bit7=1 为 LoRa 模式） */
static constexpr uint8_t MODE_LORA_SLEEP   = 0x80;
static constexpr uint8_t MODE_LORA_STDBY   = 0x81;
static constexpr uint8_t MODE_LORA_TX      = 0x83;
static constexpr uint8_t MODE_LORA_RXCONT  = 0x85;

/* IRQ 标志位 */
static constexpr uint8_t IRQ_TX_DONE       = 0x08;
static constexpr uint8_t IRQ_PAYLOAD_CRC   = 0x20;
static constexpr uint8_t IRQ_RX_DONE       = 0x40;

static SPISettings loraSpi(4000000, MSBFIRST, SPI_MODE0);
static volatile bool g_dio0_flag = false;

void IRAM_ATTR onDio0Rise() { g_dio0_flag = true; }

static uint8_t loraReadReg(uint8_t addr) {
    SPI.beginTransaction(loraSpi);
    digitalWrite(PIN_CS, LOW);
    SPI.transfer(addr & 0x7F);
    uint8_t val = SPI.transfer(0x00);
    digitalWrite(PIN_CS, HIGH);
    SPI.endTransaction();
    return val;
}

static void loraWriteReg(uint8_t addr, uint8_t val) {
    SPI.beginTransaction(loraSpi);
    digitalWrite(PIN_CS, LOW);
    SPI.transfer(addr | 0x80);
    SPI.transfer(val);
    digitalWrite(PIN_CS, HIGH);
    SPI.endTransaction();
}

static bool loraInit433MHz() {
    pinMode(PIN_CS, OUTPUT);
    digitalWrite(PIN_CS, HIGH);
    pinMode(PIN_RST, OUTPUT);
    pinMode(PIN_DIO0, INPUT);

    /* 硬件复位 */
    digitalWrite(PIN_RST, LOW);
    delay(10);
    digitalWrite(PIN_RST, HIGH);
    delay(10);

    uint8_t ver = loraReadReg(REG_VERSION);
    if (ver != 0x12) {
        Serial.printf("SX1278 not found! RegVersion=0x%02X\r\n", ver);
        return false;
    }

    /* 必须在 Sleep 模式下切换 LoRa 位 */
    loraWriteReg(REG_OP_MODE, MODE_LORA_SLEEP);
    delay(5);

    /* 433.0MHz: FRF = (433e6 * 2^19) / 32e6 = 0x6C4000 */
    uint64_t frf = ((uint64_t)433000000ULL << 19) / 32000000ULL;
    loraWriteReg(REG_FRF_MSB, (uint8_t)(frf >> 16));
    loraWriteReg(REG_FRF_MID, (uint8_t)(frf >> 8));
    loraWriteReg(REG_FRF_LSB, (uint8_t)(frf));

    /* FIFO 基址归零 */
    loraWriteReg(REG_FIFO_TX_BASE_ADDR, 0x00);
    loraWriteReg(REG_FIFO_RX_BASE_ADDR, 0x00);

    /* BW=125kHz (0x70), CR=4/5 (0x02), 显式包头 (0x00) */
    loraWriteReg(REG_MODEM_CONFIG_1, 0x72);
    /* SF=9 (0x90), 开启硬件 CRC (0x04) */
    loraWriteReg(REG_MODEM_CONFIG_2, 0x94);
    /* 同步字 */
    loraWriteReg(REG_SYNC_WORD, 0x34);
    /* PA_BOOST 输出 +17dBm (0x8F) */
    loraWriteReg(REG_PA_CONFIG, 0x8F);

    loraWriteReg(REG_OP_MODE, MODE_LORA_STDBY);
    return true;
}

static bool loraSendPacket(const uint8_t *data, uint8_t len) {
    loraWriteReg(REG_OP_MODE, MODE_LORA_STDBY);
    loraWriteReg(REG_FIFO_ADDR_PTR, 0x00);
    for (uint8_t i = 0; i < len; i++) {
        loraWriteReg(REG_FIFO, data[i]);
    }
    loraWriteReg(REG_PAYLOAD_LENGTH, len);
    loraWriteReg(REG_IRQ_FLAGS, 0xFF);
    loraWriteReg(REG_DIO_MAPPING_1, 0x40);  /* DIO0 -> TxDone */

    loraWriteReg(REG_OP_MODE, MODE_LORA_TX);

    uint32_t t0 = millis();
    while ((loraReadReg(REG_IRQ_FLAGS) & IRQ_TX_DONE) == 0) {
        if (millis() - t0 > 2000) return false;
        delay(2);
    }
    loraWriteReg(REG_IRQ_FLAGS, IRQ_TX_DONE);
    loraWriteReg(REG_OP_MODE, MODE_LORA_STDBY);
    return true;
}

static void loraStartRxContinuous() {
    loraWriteReg(REG_IRQ_FLAGS, 0xFF);
    loraWriteReg(REG_DIO_MAPPING_1, 0x00);  /* DIO0 -> RxDone */
    loraWriteReg(REG_OP_MODE, MODE_LORA_RXCONT);
}

void setup() {
    Serial.begin(115200);
    SPI.begin(18, 19, 23, PIN_CS);

    if (!loraInit433MHz()) {
        while (true) delay(1000);
    }

#if NODE_IS_TX
    Serial.println("LoRa TX node ready (433MHz, SF9, BW125k).");
#else
    attachInterrupt(digitalPinToInterrupt(PIN_DIO0), onDio0Rise, RISING);
    loraStartRxContinuous();
    Serial.println("LoRa RX node listening...");
#endif
}

void loop() {
#if NODE_IS_TX
    static uint32_t seq = 0;
    char payload[48];
    int n = snprintf(payload, sizeof(payload), "SAKUKAZE #%lu T=24.6C", (unsigned long)seq++);
    if (loraSendPacket((const uint8_t *)payload, (uint8_t)n)) {
        Serial.printf("[TX OK] %s\r\n", payload);
    } else {
        Serial.println("[TX TIMEOUT]");
    }
    delay(2000);
#else
    if (g_dio0_flag) {
        g_dio0_flag = false;
        uint8_t irq = loraReadReg(REG_IRQ_FLAGS);
        loraWriteReg(REG_IRQ_FLAGS, 0xFF);

        if ((irq & IRQ_RX_DONE) && !(irq & IRQ_PAYLOAD_CRC)) {
            uint8_t len = loraReadReg(REG_RX_NB_BYTES);
            uint8_t ptr = loraReadReg(REG_FIFO_RX_CURRENT_ADDR);
            loraWriteReg(REG_FIFO_ADDR_PTR, ptr);

            char buf[128] = { 0 };
            if (len >= sizeof(buf)) len = sizeof(buf) - 1;
            for (uint8_t i = 0; i < len; i++) {
                buf[i] = (char)loraReadReg(REG_FIFO);
            }

            int rssi = (int)loraReadReg(REG_PKT_RSSI_VALUE) - 164;
            int8_t snr = (int8_t)loraReadReg(REG_PKT_SNR_VALUE) / 4;
            Serial.printf("[RX %uB] %s | RSSI=%d dBm SNR=%d dB\r\n", len, buf, rssi, snr);
        }
    }
#endif
}
```

## 踩坑记录

1. **读 `RegVersion (0x42)` 返回 `0x00` 或 `0xFF`**：检查是否漏了 RST 硬件复位、MISO/MOSI 是否接反，或者开发板 SPI 时钟太高（建议先降到 1~4MHz 调通）。
2. **发射瞬间 ESP32 直接重启**：SX1278 发射峰值电流 >100mA，USB 细线或廉价 3.3V LDO 顶不住瞬间压降；务必在模块 3.3V 脚就近并一颗 **100µF 电解电容 + 0.1µF 瓷片电容**。
3. **不接天线测试把模块发坏**：即使放在桌面上距离只有 10 厘米，也要焊一根 **17.3cm 长的单芯导线**当 1/4 波长临时天线（433MHz 波长约 69.2cm）。
4. **切 LoRa 模式失败**：`REG_OP_MODE` 的 `Bit7 (LongRangeMode)` 只能在 **Sleep 模式** 下改写，直接从 Standby 写 `0x81` 是不会生效的！
