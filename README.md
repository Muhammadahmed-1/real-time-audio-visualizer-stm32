
# Real-Time Audio Visualizer STM32

A real-time embedded audio visualizer built on the STM32 Nucleo, featuring live time-domain and frequency-domain analysis of microphone input, displayed on an OLED screen with keypad-driven mode switching.
<img width="1288" height="490" alt="image" src="https://github.com/user-attachments/assets/1d1598df-dde1-43c3-904c-a2d8381adad1" />


![Status](https://img.shields.io/badge/status-complete-brightgreen) ![Platform](https://img.shields.io/badge/platform-STM32-blue)

## Overview

This project samples audio from a MAX4466 analog microphone amplifier using ADC3, triggered by TIM2 and buffered via DMA. The signal is processed in software to drive four real-time display modes on a 128×64 SSD1306 OLED (I2C):

- **Time-domain waveform** visualization with zoom
- **FFT-based raw spectrum** display
- **Bar-graph frequency** display
- **Trigger mode** waveform viewing

A 4×3 matrix keypad lets the user switch modes live, and a PWM-driven speaker output imitates the dominant detected frequency.

## Hardware

| Component | Role |
|---|---|
| STM32 Nucleo | Core MCU, ADC/DMA/timer control, FFT + signal processing |
| MAX4466 microphone amp | Analog audio input |
| SSD1306 OLED (128×64, I2C) | Live visual output |
| 4×3 matrix keypad | Mode selection (interrupt-driven) |
| Speaker + driver circuit | PWM tone output |

**Block diagram:** *(insert Figure 1 image here)*

## System Architecture

- **Sampling:** ADC3 at 40 kSPS (13% of max 308 kSPS), hardware-triggered by TIM2, 2048 samples per 25.6 ms window
- **Buffering:** Circular DMA with double-buffering, ~80 kB/s (well under the 672 MB/s max)
- **FFT:** ARM-optimized library, ~5.5 ms per full computation (~21% CPU duty cycle)
- **Display:** I2C2 to SSD1306, 33–40 FPS achieved (42 FPS theoretical max)

The primary system bottleneck was I2C write latency to the OLED, not the ADC/DMA/DSP pipeline, which comfortably finished within each 25.6 ms acquisition window. See [`docs/bandwidth-analysis.md`](docs/bandwidth-analysis.md) for full throughput calculations and battery-life estimates.

## Testing & Validation

The system was validated using:
- An RC transient circuit
- A function generator producing multiple waveform shapes
- Live microphone input from online sine/square tone generators
- An oscilloscope, to independently verify time-domain waveform shape and frequency-domain matching

## Repository Structure

```
.
├── Core/               # STM32 application source (ADC, DMA, TIM, keypad, OLED, FFT)
├── docs/
│   ├── bandwidth-analysis.md
│   └── figures/
├── README.md
└── ...
```

## Key Design Decisions & Reflection

- 40 kSPS sampling was a deliberate choice (satisfies Nyquist for 20 kHz audio) rather than a hardware limit.
- The OLED's 128×64 resolution and 400 kHz I2C bus limited visual smoothness for higher-frequency waveforms, though it never caused dropped samples. A future revision would use a faster SPI-based display.
- No wireless connectivity (Bluetooth/Wi-Fi) is included by design, to keep the device local-only and reduce the risk of misuse as a remote surveillance tool.
- Continuous sampling data is processed only in volatile RAM; an LED indicator toggles during active sampling as a visible "mic is live" cue.

## Team & Contributions

| Nicholas Ghattas | Muhammad Ahmed |
|---|---|
| FFT (frequency-domain) analysis, OLED FFT display, speaker output, OLED software | ADC/DMA pipeline, keypad/interrupt integration, time-domain analysis (Vpp, true Vrms, DC-offset removal), time-domain OLED display, oscilloscope-style zoom/trigger features |

## References

Implementation guided by STM32 peripheral documentation, ARM CMSIS-DSP FFT library docs, community forums, and course lab material (see full citations in project report).
