---
title: Air Conditioning Control
description: 
published: true
date: 2026-12-10T22:59:06.967Z
tags: 
editor: markdown
dateCreated: 2026-12-10T22:59:06.967Z
---

# Air Conditioning Control

## Overview

From the **Accessories** menu in TunerStudio, select **Air Conditioning Control**.

Speeduino reads the A/C request, checks the operating limits, and controls the compressor relay. It can also run the engine cooling fan, switch a separate condenser fan, and compensate for compressor load at idle.

## Configuration

![Air Conditioning settings in TunerStudio](/air-conditioning-tunerstudio.png){.align-center width=400}

### Request and compressor

- **Air Conditioning Enable** turns on the controller.
- **A/C Request Input Pin** reads the request. **Normal** is active when pulled to ground and uses an internal pull-up. **Inverted** is active high and requires a defined low level when the request is off. Check the input voltage and pin mapping for your ECU board.
- **A/C Compressor Output Pin** controls the relay or driver. **A/C Comp. Output Polarity** selects the active level at the ECU output pin. Use the board's wiring diagram to determine the polarity at the connector. Keep the vehicle's refrigerant pressure protection in the circuit.

### Delays and cutouts

- **A/C Initial Delay After Cranking** lets the engine settle before A/C is permitted after a start.
- **A/C Comp. On Delay (During Operation)** delays compressor engagement after the request is accepted. This gives idle compensation and enabled fan outputs time to respond first.
- The **RPM**, **TPS**, and **Coolant Temp.** limits inhibit the compressor. The RPM and TPS lockout timers delay re-engagement after their respective conditions clear.

### Cooling fan or separate A/C fan

- **Run Engine Cooling Fan with A/C** adds A/C demand to the existing [Thermo Fan](/en/configuration/Thermo_fan) output. For a PWM cooling fan, **Min. Duty for PWM Cooling Fan** sets a floor during A/C demand. The normal cooling curve can still command a higher duty.
- **Stand-Alone A/C Fan** is for a separate fan with its own output pin and polarity. It follows the accepted A/C request and can start before the compressor engages. Use a separate output pin if you enable both fan options.

### Idle compensation

**Idle-Up Amount** adds PWM duty or stepper steps where the selected idle mode supports it. **Idle-Up RPM Adder** increases the target in closed-loop idle control. See [Idle Control](/en/configuration/Idle).

