---
title: Trigger Setup
description: Setting up the RPM trigger input to work correctly with the Speeduino decoder
published: true
date: 2026-12-12T11:20:51.869Z
tags: 
editor: markdown
dateCreated: 2020-01-06T01:54:10.355Z
---

# Trigger Setup

## Overview

From the **Settings** menu in TunerStudio, select **Trigger Setup**. These settings tell Speeduino how to interpret the crank and cam sensor signals. Check that the ECU reads a steady RPM, acquires the required sync, and reports the correct ignition timing before starting the engine.

Some options are greyed out depending on the selected trigger pattern and other settings.

## Trigger Settings

![Trigger settings dialog](/img/constants/triggersettings.png){.align-center width=400}

- **Trigger Pattern** selects the decoder for your crank and cam signals. See [Trigger Patterns and Decoders](/decoders) for supported patterns and their setup instructions.
- **Primary base teeth** is the number of tooth positions on the primary wheel for decoders with a configurable tooth count. On a missing-tooth wheel, include the missing positions. For a 36-1 wheel, enter **36**.
- **Primary trigger speed** specifies whether the primary wheel turns at crankshaft or camshaft speed. The configured tooth count applies to one revolution of that wheel.
- **Missing teeth** is the number of consecutive missing teeth for the **Missing Tooth** decoder. Use **1** for a 36-1 wheel and **2** for a 60-2 wheel. This decoder expects one contiguous gap per wheel revolution. Patterns with multiple gaps need a compatible decoder.
- **Trigger angle multiplier** applies to the [Non-360 Dual pattern](/decoders/non-360).
- **Trigger Angle** sets the angle of the decoder's primary reference relative to top dead centre (TDC). For **Missing Tooth**, the reference is tooth #1, the first tooth after the gap. Use the decoder's page to identify its reference and confirm the setting with a timing light.
- **Skip Revolutions** sets how many engine revolutions Speeduino waits during cranking before allowing normal injector and coil firing. Adjust it separately from the decoder's synchronization settings.
- **Trigger edge** selects whether the primary input uses the rising or falling edge of the signal at the ECU. Check the decoder instructions and the board's input circuit, since the conditioner can change the signal polarity. Some decoders, including **4G63 / Miata / 3000GT** and **Chrysler NGC**, use both edges and disable this setting.
- **Secondary trigger edge** selects the rising or falling edge on the secondary input for patterns that use it. **Poll level** uses the cam input's level at a specific crank position.
- **Missing Tooth Secondary type** selects how the secondary signal is decoded. Available modes include **Single tooth cam**, **4-1 cam**, and **Poll level**. Choose the mode that matches the wheel and decoder.
- **Level for 1st phase** applies to **Poll level**. The decoder samples the cam input at crank tooth #1. Set **High** or **Low** to match the signal level for the first engine phase.
- **Trigger Filter** rejects edges that arrive too soon. The available settings are **Off**, **Weak**, **Medium**, and **Aggressive**. Stronger filtering can discard valid edges as well as noise. Use the lowest setting that gives reliable readings.
- **Re-sync every cycle** enables periodic re-sync using the applicable reference event on supported decoders. How it affects sync depends on the selected pattern. Use the decoder's setup instructions and check the trigger log if sync drops out.

## Finding tooth #1 and trigger angle

Identify the reference tooth or edge using the instructions for your [Trigger Pattern and Decoder](/decoders). For a conventional missing-tooth wheel, tooth #1 is the first tooth to pass the sensor after the gap in the engine's normal direction of rotation. The Trigger Angle uses an ATDC convention for that reference.

Verify that the timing shown by a timing light matches the commanded timing. During cranking, **Cranking advance Angle** overrides **Fixed Angle**. Use the cranking angle as the reference if you are checking timing while cranking.
