<h1 align="center">U He Hive 2 - Analog-Modeling Synth Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>U He Hive 2 - dual oscillator synth, subharmonic generator, resonant filter, arpeggiator</i></p>

<p align="center"><img src="./assets/cover.png" alt="U He Hive 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Windows Setup Button</h2>

<p align="center">
  <a href="https://c4rlonline2005.github.io/u-he-hive-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About U He Hive 2

U He Hive 2 is an analog-modeling synthesizer plugin from U-He for the Windows desktop. It combines dual oscillators, a subharmonic generator, a resonant filter, and an onboard arpeggiator, aimed at sound designers and electronic musicians building patches in a VST2, VST3, or CLAP host.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 9 compatible | DirectX 11 compatible |
| Storage | 300 MB free | 500 MB free |
| Plugin formats | VST2 or VST3 host | VST3 or CLAP host, 64-bit |

## Recipes

### Recipe N: Build a two-oscillator detuned lead
​
Create a wide lead patch using both oscillators with slight detune.

1. Open the Oscillator panel and set Osc 1 to Saw, then copy its pitch to Osc 2.
2. Nudge the Osc 2 Fine knob to about +7 cents for a beating, wide tone.
3. In the Filter section, set cutoff near 60 percent and resonance near 20 percent.
4. Assign the Mod Envelope to filter cutoff and shorten the decay for a plucked edge.

**Gotcha:** Extreme detune on Osc 2 can cancel low frequencies when the patch is played mono, so check phase with the Sub off first.

### Recipe N: Add weight with the subharmonic generator

Blend a sub octave under a bass patch without muddying the low end.

1. Load a bass preset and open the Sub section.
2. Set the Sub level around 30 percent and choose one octave down.
3. Shorten the Sub envelope decay so it tracks the main amp envelope.
4. High-pass the low band above 25 Hz in your host to keep headroom.

**Gotcha:** Stacking sub on an already sub-heavy patch pushes the mix into clipping, so recheck the master meter after blending.

### Recipe N: Shape a resonant filter sweep

Program a filter sweep that opens and closes over a held note.

1. In the Filter panel, raise resonance to about 40 percent and set the type to Lowpass.
2. Open the Mod Matrix and route Envelope 2 to cutoff with a positive amount.
3. Set Envelope 2 attack to about 800 ms and release to about 1.5 s.
4. Play a sustained note and adjust the envelope depth until the sweep peaks at the note's middle.

**Gotcha:** High resonance plus fast envelope attacks can spike output, so lower the filter drive or add a limiter on the track.

### Recipe N: Set up a clock-synced arpeggiator pattern

Make the onboard arpeggiator follow your project tempo.

1. Enable the Arpeggiator and set its clock source to Host.
2. Choose Up-Down mode and set the rate to 1/16.
3. Set the gate length to about 60 percent so notes feel detached.
4. Hold a chord and confirm the pattern locks to the project tempo.

**Gotcha:** If the host is stopped, the arpeggiator freezes in its last step, so press play before auditioning the pattern.

### Recipe N: Map a hardware knob to a macro

Assign a MIDI controller knob to a macro that moves multiple parameters.

1. Right-click the Macro 1 knob and choose MIDI Learn.
2. Twist the hardware knob you want to bind, then close the learn dialog.
3. Drag filter cutoff, Osc 2 level, and reverb mix into the Macro 1 target list.
4. Set each target's depth and sweep Macro 1 to test the range.

**Gotcha:** MIDI Learn writes to the active preset only, so save the preset after mapping or the assignment is lost.

### Recipe N: Save and recall a custom patch

Store a finished sound as a user preset you can reload later.

1. Click the preset browser and choose Save As.
2. Name the patch, pick a user folder, and add descriptive tags.
3. Confirm the plugin format shown in the save dialog matches your host.
4. Reload the preset from the browser and play a note to verify it restores.

**Gotcha:** Presets saved under a different plugin format (VST2 vs VST3) live in separate folders, so cross-format recall needs a manual export.

## FAQ

### How do I switch between Osc 1 and Osc 2 editing views?

Click the Osc tab and use the two small numbered buttons above the waveform display. Each button focuses its oscillator's controls without muting the other.

### Can I sync the arpeggiator to an external MIDI clock instead of the host?

Yes. Open the Arpeggiator settings and change the clock source from Host to MIDI Clock, then select the incoming MIDI port you want to follow.

### Where are user presets stored on Windows?

User presets default to the Documents folder under a U-He Hive 2 subfolder. You can change the path from the preset browser's Settings menu.

### Does the plugin support high-DPI display scaling?

Yes. Enable the HiDPI option in the plugin's Settings panel, then restart the host so the interface redraws at your Windows scaling percentage.

## Notes
​
U He Hive 2 is developed and published by U-He. Windows is a trademark of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies. All product names are used for identification only and remain the property of their respective owners.

<!-- m:5f13a95a64 -->

