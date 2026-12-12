---
title: Tacho Output
description: 
published: true
date: 2026-12-12T10:46:13.452Z
tags: 
editor: markdown
dateCreated: 2026-12-12T10:46:13.452Z
---

# Tacho Output

## Overview

From the **Accessories** menu in TunerStudio, select **Tacho Output**. The tachometer output sends pulses to an external RPM gauge or instrument cluster. Speeduino generates these pulses from ignition events.

## Configuration

![Tacho Output settings in TunerStudio](/tunerstudio/tacho-output.png){.align-center width=400}

- **Output pin** selects the tachometer output. **Board Default** uses the pin assigned by the selected board layout. For another pin, check your board's pinout and confirm its output circuit is compatible with the tachometer's input signal.
- **Tacho pulse mode** controls the timing and width of the output pulses.
  - **Fixed Duration** uses the configured **Pulse duration**. **Output speed** also applies in this mode.
  - **Match Dwell** starts and ends the tachometer pulse with coil charging, so its width follows ignition dwell.
- **Output speed** selects the pulse rate in Fixed Duration mode. **Normal** uses the regular pulse rate. **Half** sends every other pulse. If the gauge reads twice the ECU RPM in Normal mode, Half can correct that ratio.
- **Pulse duration** sets the fixed pulse width from 1 to 6 ms. The INI default is 2 ms.

### Startup sweep

- **Tacho sweep on boot** enables a brief gauge sweep at power-on while the engine is stopped.
- **Tacho sweep Max RPM** sets the target RPM for that sweep.

To check the pulse rate, compare the gauge against the ECU RPM shown in TunerStudio at a steady engine speed.
