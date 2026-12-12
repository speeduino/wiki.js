---
title: Fuel Temp Correction
description: 
published: true
date: 2026-12-12T10:32:27.549Z
tags: 
editor: markdown
dateCreated: 2026-12-12T10:32:27.549Z
---

# Fuel Temp Correction

## Overview

From the **Tuning** menu in TunerStudio, select **Fuel Temp Correction**. This option is available when **Flex Fuel** is enabled. Speeduino reads fuel temperature from the pulse width of the flex-fuel sensor signal and uses this curve to adjust the amount of fuel it commands. See [Flex Fuel](/en/configuration/Flex_Fuel).

## Configuration

![Fuel Temp Correction curve in TunerStudio](/tunerstudio/fuel-temp-correction.png){.align-center width=400}

- **Fuel Temperature** sets the six points on the horizontal axis. Enter them in ascending order, using the temperature units shown in TunerStudio.
- **Fuel Amount** sets the fuel multiplier at each point. **100%** leaves the fuel amount unchanged. **105%** adds 5%, and **95%** subtracts 5%.
- Speeduino interpolates between the configured points.

### Default values in Celsius

| Setting | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fuel Temperature (°C) | 0 | 15 | 30 | 45 | 60 | 75 |
| Fuel Amount (%) | 100 | 100 | 100 | 100 | 100 | 100 |

Use **Fuel Temp** and **Correction_FuelTemp** in a datalog to check the measured temperature and the applied correction.
