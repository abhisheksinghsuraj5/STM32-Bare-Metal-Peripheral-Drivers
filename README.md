# STM32F4 Bare-Metal Peripheral Drivers

Embedded C project demonstrating my implementation of low-level peripheral drivers for the ** (ARM Cortex-M4)**. The project focuses on register-level programming, interrupt handling, and embedded communication protocols without relying on high-level application libraries for the core drivers.

## Key Features

- Developed custom drivers for **GPIO, SPI, I²C, USART/UART, and RCC**
- Implemented **GPIO external interrupts** and **NVIC interrupt configuration/priority handling**
- Implemented **blocking and interrupt-driven SPI communication**
- Implemented **I²C master/slave transmit and receive**, including interrupt and error handling
- Implemented **USART transmit/receive**, baud-rate configuration, and interrupt-based communication
- Created STM32 peripheral/register definitions using memory-mapped register access
- Integrated peripherals such as a **DS1307 RTC** and **LCD** through reusable driver interfaces

## Example Applications

The repository contains practical examples covering LED/button control, external interrupts, SPI communication, I²C master/slave communication, UART, and RTC/LCD interfacing.

## Tech Stack

**Embedded C · STM32F407 · ARM Cortex-M4 · GPIO · SPI · I²C · UART/USART · NVIC · EXTI · RCC · Bare-Metal Firmware**

## Project Structure

```text
Source_code/Workspace/stm32f4xx_drivers/
├── drivers/inc     # Peripheral driver interfaces and MCU definitions
├── drivers/src     # GPIO, SPI, I2C, USART and RCC implementations
├── src             # Driver test and application examples
├── bsp             # DS1307 RTC and LCD support
└── autogen         # Startup/system support files
```

## What This Project Demonstrates

This project demonstrates my understanding of **microcontroller architecture, register-level firmware development, interrupt-driven design, peripheral communication, and reusable embedded driver development** on ARM Cortex-M microcontrollers.
