# morse-emergency-signalling-sdr
End-to-end Morse code communication system using ADALM Pluto for transmission and RTL-SDR for reception with real-time signal processing and decoding.
# Emergency Morse Code Communication System using SDR

## Project Summary

This project presents a cost-effective emergency communication system that utilizes Morse code signaling in combination with Software Defined Radio (SDR). It is specifically designed to function reliably in low-bandwidth environments and during disaster scenarios where traditional communication systems may be unavailable.

---

## Problem Statement

In critical situations, standard communication infrastructure can become unreliable or completely non-functional. Morse code offers a simple yet highly robust method of transmitting information, especially in noisy and bandwidth-limited conditions.

---

## System Design

* Generation of Morse code messages following standard timing conventions
* Baseband signal creation and modulation
* Wireless transmission and reception using SDR hardware
* Signal demodulation and decoding of Morse sequences into text

---

## Tools & Technologies

* **ADALM Pluto SDR** – Transmission
* **RTL-SDR** – Reception
* **Python** – Signal generation and encoding
* **GNU Radio** – Signal processing pipeline
* NumPy, SciPy – Numerical and signal processing support

---

## Core Capabilities

* Efficient narrowband signal transmission
* Robust performance in noisy environments
* Capability for real-time Morse code decoding

---

## Performance & Outcomes

* Reliable signal detection even under low Signal-to-Noise Ratio (SNR) conditions
* Accurate reconstruction of transmitted emergency messages

---

## Scope for Enhancement

* Support for multi-frequency communication channels
* Integration of automated emergency signal classification
* Development of a graphical interface for monitoring and control

---

## My Contribution

* Developed Morse code generation logic with proper timing standards
* Configured and implemented transmission using ADALM Pluto
* Built the SDR-based signal processing workflow
* Designed and implemented the decoding mechanism
* Conducted testing and performance evaluation under varying conditions

---
