---
title: "HC-05 / JDY-31 蓝牙串口透传模块：AT 配对与中断收发例程"
description: "经典串口蓝牙透传模块 HC-05 / JDY-31 快速上手指南，包含 AT 指令配置、串口电平注意事项、自定义帧解析与 STM32 中断收发代码。"
pubDate: 2026-12-08
tags: ["蓝牙", "HC-05", "JDY-31", "UART", "串口", "通信", "STM32"]
platform: "通用"
category: "通信"
difficulty: "入门"
---

想用手机 App 遥控小车、调 PID 参数或实时看传感器曲线，最省事的无线方案就是**蓝牙串口透传模块**（HC-05 经典蓝牙 2.0，或更便宜的 JDY-31 蓝牙 3.0 SPP）。配好对之后，对单片机来说它就完全等同于一根「无线杜邦线」——往 `USART` 发什么，手机串口助手就收到什么。

## 核心参数对比

| 参数 | HC-05 | JDY-31 |
|------|-------|--------|
| 蓝牙协议 | 经典蓝牙 2.0 SPP（支持主/从切换） | 蓝牙 3.0 SPP（仅从机） |
| 供电电压 | 3.6V ~ 6V（底板带 3.3V LDO，接 5V 最稳） | 3.6V ~ 6V（逻辑电平 3.3V） |
| 串口逻辑电平 | **3.3V** | **3.3V** |
| 默认通信波特率 | `9600`（AT 模式固定 `38400`） | `9600`（未连接时直接收 AT 指令） |
| 默认配对密码 | `1234` | `1234` |

## 硬件接线说明（交叉连接 TX ↔ RX）

| 蓝牙模块引脚 | 功能说明 | STM32F103 (USART2) |
|-------------|---------|-------------------|
| VCC | 5V 供电 | 5V |
| GND | 地线 | GND |
| TXD | 模块发送 | PA3 (USART2_RX) |
| RXD | 模块接收 | PA2 (USART2_TX) |
| STATE | 连接状态（可选，连上输出高电平） | 可悬空或接普通 GPIO 输入 |
| EN / KEY | 进入 AT 模式按键（HC-05 专用） | 按住板上微动开关再上电 |

```text
STM32F103C8T6            HC-05 / JDY-31
   5V   ────────────────► VCC
   GND  ────────────────► GND
   PA2 (TX) ────────────► RXD  (务必交叉!)
   PA3 (RX) ◄───────────  TXD
```

## 常用 AT 配置指令速查

- **HC-05 进 AT 模式**：按住模块上的小按键不松手 → 上电 → 看到指示灯变成**慢闪（约 2 秒一次）**后松开；串口助手设为 `38400, 8N1`，**勾选发送新行 `\r\n`**。
- **JDY-31 进 AT 模式**：未连接手机时直接用 `9600, 8N1` 发带 `\r\n` 的指令即可。

| 用途 | HC-05 指令 | JDY-31 指令 |
|------|-----------|------------|
| 测试通信 | `AT` → `OK` | `AT` → `OK` |
| 修改蓝牙名 | `AT+NAME=SakukazeCar` | `AT+NAMESakukazeCar` |
| 修改配对码 | `AT+PSWD="1234"` | `AT+PIN1234` |
| 改透传波特率（115200） | `AT+UART=115200,0,0` | `AT+BAUD8` |
| 恢复出厂设置 | `AT+ORGL` | `AT+DEFAULT` |

## STM32 HAL 串口中断收发与文本命令解析

别在主循环里用阻塞式 `HAL_UART_Receive` 傻等数据！下面给出一套轻量实用的**单字节中断接收 + 换行符分帧解析**例程，手机发 `LED=1\n`、`SPD=60\n` 等指令即可实时控制单片机。

### bt_uart.h

```c
#ifndef __BT_UART_H
#define __BT_UART_H

#include "stm32f1xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define BT_RX_BUF_SIZE  64U

void BT_Init(UART_HandleTypeDef *huart);
void BT_OnRxCpltCallback(UART_HandleTypeDef *huart);
bool BT_PollLine(char *out_line, uint16_t max_len);
void BT_SendString(const char *str);

#endif
```

### bt_uart.c

```c
#include "bt_uart.h"
#include <string.h>

static UART_HandleTypeDef *s_huart = NULL;
static uint8_t  s_rx_byte = 0;
static char     s_line_buf[BT_RX_BUF_SIZE];
static uint16_t s_line_len = 0;
static volatile bool s_line_ready = false;

void BT_Init(UART_HandleTypeDef *huart)
{
    s_huart = huart;
    s_line_len = 0;
    s_line_ready = false;
    HAL_UART_Receive_IT(s_huart, &s_rx_byte, 1);
}

/* 在 HAL_UART_RxCpltCallback() 中调用此函数 */
void BT_OnRxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart != s_huart) return;

    if (!s_line_ready) {
        if (s_rx_byte == '\n' || s_rx_byte == '\r') {
            if (s_line_len > 0U) {
                s_line_buf[s_line_len] = '\0';
                s_line_ready = true;
            }
        } else if (s_line_len < BT_RX_BUF_SIZE - 1U) {
            s_line_buf[s_line_len++] = (char)s_rx_byte;
        } else {
            /* 超长保护：丢弃溢出帧，防止锁死 */
            s_line_len = 0;
        }
    }

    HAL_UART_Receive_IT(s_huart, &s_rx_byte, 1);
}

bool BT_PollLine(char *out_line, uint16_t max_len)
{
    if (!s_line_ready) return false;

    strncpy(out_line, s_line_buf, max_len - 1U);
    out_line[max_len - 1U] = '\0';

    s_line_len = 0;
    s_line_ready = false;
    return true;
}

void BT_SendString(const char *str)
{
    if (s_huart == NULL) return;
    HAL_UART_Transmit(s_huart, (uint8_t *)str, (uint16_t)strlen(str), 100);
}
```

### 主循环指令处理示例

```c
#include "bt_uart.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

extern UART_HandleTypeDef huart2;

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    BT_OnRxCpltCallback(huart);
}

void app_bt_demo(void)
{
    char cmd[64];
    BT_Init(&huart2);
    BT_SendString("BT READY\r\n");

    for (;;) {
        if (BT_PollLine(cmd, sizeof(cmd))) {
            if (strcmp(cmd, "LED=1") == 0) {
                HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
                BT_SendString("OK: LED ON\r\n");
            } else if (strcmp(cmd, "LED=0") == 0) {
                HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
                BT_SendString("OK: LED OFF\r\n");
            } else if (strncmp(cmd, "SPD=", 4) == 0) {
                int speed = atoi(cmd + 4);
                char ack[32];
                snprintf(ack, sizeof(ack), "OK: SPEED=%d\r\n", speed);
                BT_SendString(ack);
            } else {
                BT_SendString("ERR: UNKNOWN CMD\r\n");
            }
        }
    }
}
```

## 踩坑记录

1. **苹果 iPhone 搜不到 HC-05 / JDY-31**：iOS 系统不对第三方 App 开放经典蓝牙 SPP，只开放 **BLE（低功耗蓝牙，如 JDY-23 / HC-08 / ESP32 BLE）**；用 HC-05 / JDY-31 请使用安卓手机配「蓝牙串口调试助手」。
2. **TX 接 TX、RX 接 RX 导致毫无反应**：这是串口新手头号错误，永远是 **MCU_TX → 模块_RXD**、**MCU_RX → 模块_TXD**。
3. **发 AT 指令没回复**：95% 是没勾选**回车换行 `\r\n`**，或者 HC-05 忘了在 AT 模式下把波特率切到 `38400`。
4. **用 5V 单片机（如 Arduino UNO）接 RXD 时建议加分压**：虽然 VCC 接 5V，但模块内部芯片 RXD 脚耐压仅 3.3V，长期直连 5V TX 容易把接收脚打坏，串联 1kΩ + 2kΩ 分压最保险。
