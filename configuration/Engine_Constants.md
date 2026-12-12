---
title: Engine Constants
description: 
published: true
date: 2026-12-12T11:06:05.084Z
tags: 
editor: markdown
dateCreated: 2020-01-06T01:53:54.869Z
---

# Engine Constants

## Overview

From the **Settings** menu in TunerStudio, select **Engine Constants**. Set up the board, engine and injector layout before calculating Required Fuel.

![Engine constants menu](/img/TunerStudio/TS_8.png){.align-center width=300}

## Configuration

![Engine constants dialog](/img/constants/engine.png){.align-center width=400}

### Required Fuel Calculator

Required Fuel is the base injection time calculated for 100% volumetric efficiency (VE). Enter the engine displacement, cylinder count, injector flow rate and stoichiometric air–fuel ratio. The squirts and staging settings affect how TunerStudio scales the calculated fuel for the injection setup. Changing Required Fuel scales the base fuel calculation across the VE table.

> Set the engine and injector options before calculating Required Fuel. For four-stroke sequential injection, Speeduino schedules one squirt per engine cycle. Use **2 squirts** and **Alternating** in TunerStudio when calculating Required Fuel for this setup.
{.is-info}

### Engine and fuel settings

- **Control Algorithm** selects the load source for the fuel table.
- **Squirts per Engine Cycle** sets the requested number of injection events per cycle. A four-stroke cycle is 720° and a two-stroke cycle is 360°.
- **Injector Staging** selects **Simultaneous** or **Alternating** scheduling for non-sequential injection. In sequential mode it still affects the Required Fuel calculation.
- **Engine stroke** selects two-stroke or four-stroke operation.
- **Number of cylinders** sets the engine's cylinder count.
- **Injector Port Type** selects whether fuel is injected at the individual ports or at the throttle body. This affects which fueling configurations are available, including staged injection on engines with more than four cylinders.
- **Number of injectors** sets the number of primary injectors. In a typical port-injected setup, enter one per cylinder.
- **Engine Type** selects **Even fire** when firing events are equally spaced and **Odd fire** when they are unevenly spaced. For odd-fire engines, enter the angles for the applicable outputs under **Oddfire Angles**. This dialog provides angles for channels 2 through 4.
- **Stoichiometric ratio** sets the stoichiometric air–fuel ratio for the fuel. For flex fuel, use the primary fuel.

### Board and injector layout

- **Board Layout** selects the default I/O mapping for your Speeduino board. Check the board's pinout before selecting it. The firmware mappings are in [pinMapping.cpp](https://github.com/speeduino/speeduino/blob/master/speeduino/src/pins/pinMapping.cpp).
- **Injector Layout** selects how injection is scheduled.
  - **Paired** uses shared outputs for injectors grouped by the wiring.
  - **Semi-Sequential** can drive injectors on separate channels in timed groups. Firmware supports 4, 5, 6 or 8 cylinders in this mode, subject to the injector setup and available outputs.
  - **Sequential** uses one injector output per cylinder and requires a trigger pattern that can identify engine phase. The number of available injector channels depends on the firmware build. Speeduino falls back to **Paired** if the build has fewer injector channels than cylinders.
- **Injector Pairing** selects **1+3 & 2+4** or **1+4 & 2+3** on a four-cylinder setup. Match the pairing to the firing order and output wiring. The setting also applies if four-cylinder sequential injection temporarily runs semi-sequential during partial sync.

### MAP sampling

| Method | How Speeduino updates the MAP reading |
| --- | --- |
| **Instantaneous** | Uses the latest filtered reading. |
| **Cycle Average** | Averages readings over two crankshaft revolutions. |
| **Cycle Minimum** | Uses the lowest reading over two crankshaft revolutions. |
| **Event Average** | Averages readings between ignition events. |

**MAP Sample switch point** uses instantaneous sampling at or below the selected RPM. Above that RPM, the chosen sampling method can run once its conditions are met. The default is **0 RPM**.
