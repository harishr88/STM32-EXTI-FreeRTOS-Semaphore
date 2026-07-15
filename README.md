# STM32 EXTI Hardware Interrupt with FreeRTOS Binary Semaphore

## Overview
Button press detection using hardware EXTI interrupt on STM32F103 Blue Pill. ISR signals a FreeRTOS task via binary semaphore — the professional pattern used in production embedded firmware.

## Hardware Used
- STM32F103C8T6 Blue Pill
- Push button connected to PA0
- Onboard LED on PC13
- ST-Link V2 for flashing

## How It Works
- Button pressed triggers EXTI0 hardware interrupt instantly
- ISR releases binary semaphore in under 1 microsecond
- FreeRTOS wakes ButtonTask from blocked state
- Task debounces and toggles LED

## Why Not Polling
- Polling checks button every 100ms wasting CPU cycles
- EXTI fires the moment button is pressed
- CPU sleeps until event occurs saving power
- Critical for battery powered and time sensitive systems

## Concepts Demonstrated
- EXTI hardware interrupt configuration on PA0
- NVIC interrupt priority configuration
- Binary semaphore for ISR to task signaling
- FreeRTOS task blocking with osWaitForever
- Debouncing handled in task not ISR
- ISR kept under 1 microsecond

## What I Learned
- Hardware interrupts fire independently of software
- ISR must only signal never process
- FreeRTOS semaphore safely transfers signal from ISR to task
- osWaitForever puts task to sleep with zero CPU usage
- Debounce belongs in task not ISR

## Tools Used
- STM32CubeIDE 2.1.1
- FreeRTOS CMSIS-RTOS v2
- ST-Link V2
- STM32F103C8T6 Blue Pill

## Interview Questions This Project Answers
- What is EXTI and how does it differ from polling
- Why must ISRs be kept short
- What is a binary semaphore and when to use it
- How to signal a FreeRTOS task from an ISR
- Difference between semaphore and queue
