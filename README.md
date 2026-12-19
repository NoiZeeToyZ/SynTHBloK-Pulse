# PULSE

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Pulse.png" height="380" alt="PULSE in VCV Rack">

A triggerable LFO and VCA voice in one. One oscillator runs from 0.01 Hz up to audio, with a morphing wave, start phase, pitch sweep, a looping ADSR, an LP / BP filter, drive and tape flutter. FREE runs it as a plain LFO, LOOP cycles its envelope by itself, and 1-SHOT plays it from a trigger or gate: an 808 sub under the kick, a flutter bass, a swelling pad or a slow wobble on a filter. Eight presets to start from; audio, raw LFO, envelope and end-of-cycle outs.

## In this repo

Module: **PULSE**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/Pulse_dsp.hpp`](src/Pulse_dsp.hpp)
- [`src/SynTHBloKPulse.cpp`](src/SynTHBloKPulse.cpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Pulse/commits): from when PULSE was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKPulse.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKPulse.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
