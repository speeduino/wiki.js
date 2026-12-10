---
title: Water/Methanol Injection (WMI)
description: 
published: true
date: 2026-12-10T23:26:05.084Z
tags: 
editor: markdown
dateCreated: 2026-12-10T23:26:05.084Z
---

# Water/Methanol Injection (WMI)

## Overview

From the **Accessories** menu in TunerStudio, select **WMI Control**. Speeduino can switch or PWM a water/methanol injection output based on engine speed, throttle position, manifold absolute pressure (MAP), and intake air temperature (IAT).

## Configuration

![WMI Control dialog in TunerStudio](/tunerstudio/wmi-control.png){.align-center width=400}

### Activation settings

- **WMI Control Enabled** turns on WMI control.
- **WMI min TPS**, **WMI min RPM**, **WMI min MAP**, and **WMI min IAT** set the minimum conditions for injection. The engine must be running and all four thresholds must be met.
- **WMI max MAP** sets the 100% duty point in Proportional mode. Set it above **WMI min MAP**.

### WMI modes

| Mode | Output behavior |
| --- | --- |
| **Simple** | Commands 100% duty when the activation conditions are met. |
| **Proportional** | Ramps duty from 0% at **WMI min MAP** to 100% at **WMI max MAP**. |
| **Openloop** | Looks up the commanded duty in the **WMI duty cycle** table by RPM and MAP. |
| **Closedloop** | Uses the fuel injector pulse width as the base, adds **WMI offset**, and applies the RPM/MAP table as a percentage correction. The firmware mode uses the fuel command as its reference and has no water/methanol flow feedback. |

### Outputs and tank level

- **WMI PWM output pin** selects the control output. **WMI PWM freq.** sets its frequency. WMI shares the VVT2 output channel and the VVT PWM frequency setting. Disable VVT2 to use WMI.
- **WMI enabled output pin** is active when a nonzero WMI duty is commanded.
- **WMI tank empty input** enables the low-level switch. Set its pin and polarity to match the switch. Speeduino inhibits injection when it detects an empty tank.
- **WMI tank indicator output** configures the output pin and polarity for the tank-level indicator.

### Ignition correction

**Ignition advance correction** enables the **WMI Timing Advance** curve. Speeduino applies the correction when the WMI thresholds are met and the tank is not reported empty. The correction uses those conditions without measuring actual fluid flow.
