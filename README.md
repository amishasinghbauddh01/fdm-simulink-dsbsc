# Frequency Division Multiplexing (FDM) — Simulink System Design

A 3-channel **Double Sideband Suppressed Carrier (DSB-SC) Frequency Division Multiplexing (FDM)** transmitter and demultiplexing receiver modeled and verified in **MATLAB/Simulink** for *Analog and Digital Communication* at **Gati Shakti Vishwavidyalaya**.

## System Overview

- **Modulation Scheme:** DSB-SC product modulation ($s_i(t) = m_i(t)\sin(2\pi f_{ci}t)$)
- **Solver & Timing:** Fixed-step discrete solver (`FixedStepDiscrete`), step size $T_s = 2 \times 10^{-5}\text{ s}$ ($F_s = 50\text{ kHz}$), simulation window $0.0\text{ s}$ to $0.1\text{ s}$
- **Signal Parameters:** Unit amplitude ($1\text{ V}$), zero phase, zero DC bias, sample time $2 \times 10^{-5}\text{ s}$

| Channel | Message $m_i(t)$ | Message Freq. | Carrier $c_i(t)$ | Carrier Freq. | Sidebands ($f_{ci} \mp f_{mi}$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | $\sin(2\pi \cdot 100t)$ | $100\text{ Hz}$ | $\sin(2\pi \cdot 2000t)$ | $2000\text{ Hz}$ | $1.9\text{ kHz}$ (LSB), $2.1\text{ kHz}$ (USB) |
| **2** | $\sin(2\pi \cdot 200t)$ | $200\text{ Hz}$ | $\sin(2\pi \cdot 4000t)$ | $4000\text{ Hz}$ | $3.8\text{ kHz}$ (LSB), $4.2\text{ kHz}$ (USB) |
| **3** | $\sin(2\pi \cdot 300t)$ | $300\text{ Hz}$ | $\sin(2\pi \cdot 6000t)$ | $6000\text{ Hz}$ | $5.7\text{ kHz}$ (LSB), $6.3\text{ kHz}$ (USB) |

## Receiver Architecture

1. **Bandpass Filter Bank:** Discrete IIR filters (`Direct form II`) centered around $2\text{ kHz}$, $4\text{ kHz}$, and $6\text{ kHz}$ to isolate each channel.
2. **Coherent Detection:** Mixers driven by local oscillators at $2\text{ kHz}$, $4\text{ kHz}$, and $6\text{ kHz}$ produce $\frac{1}{2}m_i(t)$ plus double-frequency terms at $2f_{ci}$.
3. **Low-Pass Filtering & Gain:** Discrete IIR low-pass filters remove the $2f_{ci}$ components, followed by a gain block of `2` to restore the original $1\text{ V}$ peak amplitude.

## Authors

- Swapnil Saraswat (`24EC043`)
- Amisha Singh (`24EC103`)
- Ananya Kasaudhan (`24EC104`)
- Pranjal Sharma (`24EC111`)

**Course:** Analog and Digital Communication (Semester V)  
**Instructor:** Dr. Kiran Gunde
