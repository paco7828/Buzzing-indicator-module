# Scooter Indicator Buzzer Module

A compact PCB module designed for motorcycles to provide audible feedback whenever the turn signals are active. This prevents leaving the indicators on accidentally after completing a turn, improving road safety.

---

## Overview

Many motorcycles lack an audible indicator chime or automatic turn signal cancellation. This hardware module taps into the left and right indicator lines, passes the signal through isolating diodes, and routes the power to a piezobuzzer. A DIP switch is included to easily enable or disable the chime without modifying the vehicle's original wiring every time.

---

## Components Required

| Qty | Component | Description |
| :--- | :--- | :--- |
| **3** | PCB Screw Terminal Blocks | 2-pin screw terminals (Right Indicator +/-, Left Indicator +/-, Buzzer Output +/-) |
| **2** | 1N5819 Diodes | Schottky Diodes (low forward voltage drop for signal isolation) |
| **1** | DIP Switch | 1-position (for enabling/disabling the buzzer) |
| **1** | Piezo Buzzer | 12V active buzzer |