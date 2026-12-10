---
title: Fuel and Oil Pressure
description: 
published: true
date: 2026-12-10T23:08:54.122Z
tags: 
editor: markdown
dateCreated: 2026-12-10T23:08:54.122Z
---

# Fuel and Oil Pressure

## Overview

From the **Accessories** menu in TunerStudio, select **Fuel/Oil pressure**. The **Pressure Transducers** dialog configures the analog fuel and oil pressure sensors. Each sensor has its own settings and live gauge.

## Configuration

![Pressure Transducers dialog in TunerStudio](/tunerstudio/fuel_oil_pressure.png){.align-center width=400}

### Sensor settings

- **Enabled** turns on pressure measurement for that sensor.
- **Pin** selects the analog input wired to the sensor signal. Use an input available on your ECU board.
- **Common Sensors** fills in the calibration fields from a preset. Check the resulting values against the sensor datasheet, since sensors with the same pressure rating can have different voltage ranges.
- **Pressure at 0v** and **Pressure at 5v** define the endpoints of the linear voltage-to-pressure conversion. Use the units shown in TunerStudio.

### Calibrating a 0.5–4.5 V sensor

A linear 0–10 bar sensor that outputs 0.5 V at 0 bar and 4.5 V at 10 bar has a slope of 2.5 bar per volt. In a project displaying bar, enter **−1.25 bar** for **Pressure at 0v** and **11.25 bar** for **Pressure at 5v**. This gives 0 bar at 0.5 V and 10 bar at 4.5 V.

> Use the pressure values extrapolated to 0 V and 5 V for these two fields. After saving, check the reading against a known pressure or a reference gauge.
{.is-info}

### Gauges and protection

With the sensor enabled, use the corresponding pressure gauge or datalog channel to check its reading. To configure a response to low oil pressure, open **Engine Protection → Oil Pressure** and set up the protection separately. See [Engine Protection](/en/configuration/Engine_Protection).
