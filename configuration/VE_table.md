---
title: Fuel (VE) table / map
description: Configuration of the main fuel / VE table 
published: true
date: 2026-12-12T11:35:27.786Z
tags: fuel, fuel table, tuning, ve table
editor: markdown
dateCreated: 2020-06-18T00:47:09.502Z
---

# Fuel (VE) Table

## Overview

From the **Tuning** menu in TunerStudio, select **VE Table**. The table sets the base fuel multiplier at each engine speed and load. Speeduino interpolates between the configured RPM and load points.

![VE Table in TunerStudio](/img/tuning/ve_table.png){.align-center width=450}

## Configuration

Set the primary load source under **Control Algorithm** in [Engine Constants](/en/configuration/Engine_Constants).

| Load source | What the table uses |
| --- | --- |
| **MAP** (Speed Density) | Intake manifold absolute pressure in kPa. |
| **TPS** (Alpha-N) | Throttle position in percent. |
| **IMAP/EMAP** | Intake manifold absolute pressure divided by exhaust manifold absolute pressure, multiplied by 100. |

The interpolated VE value scales **Required Fuel**. A value of 80 scales the base amount to 80% of Required Fuel. Speeduino then applies the configured multipliers and fuel corrections, and accounts for injector opening time when calculating the pulse width.

### Multiply VE value by MAP ratio

- **Off** uses the VE value without an additional MAP multiplier.
- **Fixed** multiplies the base fuel amount by MAP divided by 100 kPa.
- **Baro** multiplies the base fuel amount by MAP divided by the barometric pressure reading.

This multiplier applies independently of the table's load source. The [Barometric Correction](/en/configuration/Barometric_Correction) curve is a separate fuel correction.

### Legacy AFR options

- **Multiply by ratio of AFR to Target AFR** multiplies the base fuel amount by measured AFR divided by target AFR. It applies with a wideband O₂ sensor after the configured EGO startup delay.
- **Multiply by ratio of stoich AFR/target AFR (incorporate AFR)** multiplies the base fuel amount by stoichiometric AFR divided by target AFR. This uses the commanded target even when EGO feedback is disabled.

> Changing the MAP multiplier or either legacy AFR option changes the fuel calculation. Retune the VE table after changing one of these settings.
{.is-warning}

## Secondary Fuel Table

From **Tuning**, select **Second fuel Table**. The secondary table can use its own RPM and load bins and its own **Load source**. **Off** leaves the primary table in use.

![Secondary Fuel Table in TunerStudio](/img/tuning/2nd_fuel_table.png){.align-center width=450}

### Blended modes

- **Multiplied %** treats the secondary value as a percentage of the primary value. A secondary value of 100 leaves the primary value as-is. On an individual throttle body setup, for example, the primary table can use TPS and the secondary table can apply a MAP-based multiplier.
- **Added** adds the secondary value to the primary value. A secondary value of 0 leaves the primary value as-is.

Both blended modes cap the combined VE at 255.

| Mode | Primary value | Secondary value | Combined VE |
| --- | ---: | ---: | ---: |
| Multiplied % | 75 | 100 | 75 |
| Multiplied % | 80 | 150 | 120 |
| Multiplied % | 90 | 80 | 72 |
| Added | 75 | 10 | 85 |

### Switched modes

- **Switched - Conditional** uses the secondary table when the selected variable is strictly above the configured threshold. Choose **RPM**, **MAP**, **TPS**, or **ETH%** (ethanol content). At or below the threshold, the primary table is active.
- **Switched - Input based** uses the secondary table when the configured input matches the selected polarity. For a switch that pulls the ECU input to ground when active, select **Low** and enable the internal pull-up. Check your ECU's pinout for a suitable input.
