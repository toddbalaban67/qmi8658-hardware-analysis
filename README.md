# QMI8658A AttitudeEngine (AE) Engineering Analysis & AAR

## 1. Executive Summary
This document details an engineering investigation into utilizing the hardware-accelerated **AttitudeEngine (AE)** DSP core on the QMI8658A IMU (integrated on the Waveshare ESP32-S3-Matrix board). 

While the silicon revision ID (`0x7C`) theoretically indicates the "A" variant capable of AE functionality, rigorous register probing confirmed the internal DSP is inaccessible for end-user implementation. Attempts to initialize the engine resulted in an undocumented firmware/USID memory dump, proving the DSP core is either physically fused-out at the factory or requires proprietary, inaccessible microcode.

To maintain robust orientation tracking, development has pivoted to a **host-side software sensor fusion architecture** using a Mahony filter on a dedicated ESP32-S3 FreeRTOS task.

---

## 2. Hardware & Bus Environment
For developers attempting to replicate this test, note the specific physical layer constraints:
* **Host MCU:** ESP32-S3 (Dual-Core)
* **IMU:** QMI8658A
* **I2C Address:** `0x6B` (Note: AD0 pin is strapped HIGH on the Waveshare Matrix board. Standard datasheet address is `0x6A` when AD0 is LOW).

---

## 3. Investigative Log (Trial & Error)

### Initial State & Validation
We first verified the exact silicon variant by polling the identity registers:
* **WHO_AM_I (0x00):** `0x05` (Confirms QMI8658 family)
* **REVISION (0x01):** `0x7C` (Confirms A-variant silicon)

### The Test Matrix
We established a known baseline state and systematically probed the `CTRL6` (AE ODR), `FIFO_CTRL`, and `CTRL9` (Motion on Demand / Trigger) registers to force the DSP out of its default identity state (`W=16384`, `X,Y,Z=0`).

| Register | Purpose | Command | Observation |
| :--- | :--- | :--- | :--- |
| **0x07** | `CTRL6` (AE ODR) | `0x20` | Set to 125Hz. No output transition. |
| **0x14** | `FIFO_CTRL` | `0x02` | Stream Mode enabled. FIFO count remained 0. |
| **0x0A** | `CTRL9` (MoD) | `0x0C` | Triggered undocumented diagnostic memory dump. |

### The "Smoking Gun" (Diagnostic Memory Dump)
Upon sending the trigger commands to `CTRL9`, the output registers (`0x49` - `0x56`) did not update with motion quaternions. Instead, they locked into a repetitive loop, outputting the following raw byte sequence:

```text
Buffer [0-7]: 0x0E, 0x03, 0x01, 0x00, 0x80, 0x00, 0x11, 0x00...
Integer Val : W:782 X:1 Y:128 Z:17


// 1. Initial State Configuration
uint8_t setup_sequence[][2] = {
    {0x02, 0x60}, // CTRL1: SPI 4-wire, Enable Address Auto-Increment
    {0x03, 0x03}, // CTRL2: Accel 125Hz, 4g
    {0x04, 0x03}, // CTRL3: Gyro 125Hz, 512dps
    {0x07, 0x20}, // CTRL6: AttitudeEngine ODR 125Hz
    {0x08, 0x0B}  // CTRL7: Enable Gyro, Accel, and AE bits
};
// (Execute standard I2C writes for setup array here)

// 2. Probe Sequence
Wire.beginTransmission(0x6B); // AD0 pulled HIGH
Wire.write(0x0A);             // CTRL9 Command Register
Wire.write(0x0C);             // MoD Trigger Command
Wire.endTransmission();
delay(10);                    // Required processing window

// 3. Read Signature
uint8_t buffer[8];
Wire.beginTransmission(0x6B);
Wire.write(0x49);             // First output register (DQW_L)
Wire.endTransmission(false);
Wire.requestFrom(0x6B, 8);
// Output will lock to Firmware ID if AE is unavailable.
