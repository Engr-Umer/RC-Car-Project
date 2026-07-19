# Android Controlled RC Car with Obstacle's Distance Measurement

A Bluetooth-controlled RC car built around a PIC16F877A microcontroller, steered from an Android phone and capable of measuring obstacle distance in real time via an ultrasonic sensor, with live readout on an onboard LCD.

**Authors:** Muhammad Umer Mujahid, Muhammad Faizan Nusrat, Muhammad Shehroz Tariq, Muhammad Abdullah
**Course:** Microprocessors and Microcontrollers Lab — B.Sc Electrical Engineering, 4th Semester
**Instructor:** Madam Komal Munir · University of Engineering and Technology, Taxila · Session 2020

## Objective

Control a toy car over Bluetooth from an Android device, while continuously measuring and displaying the distance to obstacles ahead of it.

## Components

PIC16F877A · HC-06 Bluetooth module · HC-SR04 ultrasonic sensor · L298N dual H-bridge motor driver · 16x2 LCD · 2N2222 transistors · gear motors · 8 MHz crystal oscillator · potentiometer (LCD contrast) · buzzer · LEDs (front/back/signal) · 12V battery · 5V voltage regulator

## System Architecture

![Circuit diagram](circuit-diagram.png)

| Port | Function |
|---|---|
| RB0, RB1 | HC-SR04 Trigger / Echo |
| RB2–RB7 | 16x2 LCD data/control lines |
| RC6, RC7 (TX/RX) | HC-06 Bluetooth (UART, 9600 bps) |
| RD0–RD3 | L298N motor driver inputs (IN1–IN4) |
| RD4–RD7 | Buzzer, backlight, signal light, front light |

The circuit was designed and simulated in **Proteus**; firmware was written and compiled in **MikroC for PIC**.

## How It Works

**Distance measurement:** The PIC triggers a 10 µs pulse on the SR-04's Trigger pin, then times how long the Echo pin stays high using Timer1. That elapsed time is converted to centimeters (`distance = timer_value / 58.82`, with a small calibration offset) and shown on the LCD. Readings outside the sensor's 2–400 cm range are flagged as "Out of Range."

**Bluetooth control:** The HC-06 module receives single-character commands over UART from a paired Android app. Each character maps to a specific `PORTD` output pattern that drives the L298N's motor inputs, producing eight directions of movement:

| Command | Action | Command | Action |
|---|---|---|---|
| `F` | Forward | `R` | Right |
| `B` | Backward | `L` | Left |
| `G` | Forward-Left | `I` | Forward-Right |
| `H` | Backward-Left | `J` | Backward-Right |

Additional single-character codes independently control the horn/buzzer and the front, back, and signal LEDs.

## Simulation Results

Verified in Proteus across all major motion states (forward, backward, left, right) with live distance readout on the LCD:

![Moving forward simulation with live distance readout](moving-forward-simulation.png)

## Applications

- Remote-controlled vehicles for law enforcement and military use
- Entertainment / educational robotics for hobbyists
- Reconnaissance in environments hazardous to humans

## Tools

Proteus (circuit design & simulation) · MikroC for PIC (firmware) · PIC16F877A

## References

- [PIC16F877A Datasheet — Microchip](https://www.microchip.com/en-us/product/PIC16F877A)
- [Proteus — Labcenter Electronics](https://www.labcenter.com/)
- [MikroC for PIC — mikroE](https://www.mikroe.com/mikroc-pic)
