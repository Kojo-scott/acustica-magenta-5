<h1 align="center">Acustica Magenta 5 - Analog Channel Strip Plugin for Windows 10/11</h1>

<p align="center"><i>Acustica Magenta 5 is an analog-modeled channel strip plugin from Acustica Audio that combines EQ, compression, and saturation in a single signal path. It is aimed at mixing and mastering engineers who want the tone of classic console hardware inside their DAW on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Acustica Magenta 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kojo-scott.github.io/acustica-magenta-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Acustica Magenta 5

Acustica Magenta 5 is a channel strip plugin built by Acustica Audio, a company known for modeling analog hardware in software. What separates it from a plain bundle of separate EQ and compressor plugins is that the EQ curves, compressor section, and saturation stage are wired together as one strip, so the signal passes through them in a fixed order the way it would through a real console channel.

The plugin is made for studio work on Windows 10 and 11, where it runs inside a DAW as a VST3 or AAX plugin. Most people load one instance per track to shape tone and dynamics before the mix bus, and it sits comfortably next to other plugins in a session because it does not require a separate host application or an outboard unit to sound right.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core or better |
| RAM | 8 GB | 16 GB |
| GPU or network | Any display adapter; internet for download and license activation | Dedicated GPU not needed |
| Storage | 2 GB free for installer and library | SSD with 5 GB free |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with VST3 and sidechain support |

## What It Does

* Shapes frequency balance with modeled EQ curves borrowed from console hardware.
* Compresses dynamic range through a section that reacts to level the way the original circuit does.
* Adds harmonic saturation to thicken thin sources and glue a mix together.
* Chains EQ, compression, and saturation in one fixed signal path so the order matches real hardware.
* Runs as a VST3 or AAX plugin inside a DAW on Windows 10 and 11.
* Lets you save and recall presets so a channel setting can be reused across tracks and sessions.
* Reports gain reduction and level so you can see how hard each stage is working.

## Why It's Useful

If you have ever tried to recreate the sound of a console channel with three separate plugins, you know the problem: the EQ, the compressor, and the saturation each add their own color, and the order you stack them changes the result. Magenta 5 puts them in one strip with a fixed order, so the result is predictable and you spend less time rearranging plugins.

It also helps when a mix sounds thin or disconnected. A little saturation on a bass or a drum bus can add weight that EQ alone cannot, and having that stage in the same window as the compressor means you can dial in the two together instead of guessing. For mastering sessions, the strip gives you a single, consistent tone shaping tool that behaves the same on every track.

The plugin also reduces the number of decisions you have to make. Instead of auditioning several compressors and several EQs, you work inside one interface with one character, which keeps a session moving and makes it easier to keep a whole record sounding like one record.

## Getting Started

1. Download the Magenta 5 installer from the Acustica Audio website and run it, choosing the VST3 and AAX formats your DAW supports.
2. Open your DAW on Windows and rescan plugins, then confirm Magenta 5 appears in the VST3 or AAX list.
3. Insert Magenta 5 on a single track, such as a drum bus or a vocal, before adding any other processing.
4. Set the input level so the meter sits around the middle of its range, then adjust the EQ section first to shape the tone.
5. Move to the compressor section and lower the threshold until you see a few dB of gain reduction, then set the saturation stage to taste.
6. Save the result as a preset and compare it against the bypassed signal to confirm the change is doing what you want.

## Common Tasks

**Shape a vocal with the EQ section.** Insert Magenta 5 on the vocal track, open the EQ section, and cut a little low midrange while adding presence in the upper mids. Keep the compressor and saturation stages inactive until the tone is right.

**Glue a drum bus.** Load Magenta 5 on the drum bus, engage the compressor with a moderate ratio and a slow attack so transients pass through, then add a small amount of saturation. Watch the gain reduction meter to keep it under a few dB.

**Warm up a DI bass.** Place Magenta 5 on the bass track and push the saturation stage until the low end thickens, then use the EQ to trim any harsh upper harmonics the saturation introduces. A/B against bypass to confirm the bass still sits in the mix.

**Save a channel preset for a whole session.** Dial in a setting you like on one track, open the preset menu, and save it under a name like "Drum Bus Basic." Recall it on other tracks and adjust the input level for each source.

## FAQ

### Does Magenta 5 need a separate license manager or iLok dongle?

Acustica Audio plugins are typically authorized through the vendor's own account system rather than a physical dongle. Check the Acustica Audio site for the current activation method before you install.

### Can I run Magenta 5 on a laptop with 8 GB of RAM?

Yes, the plugin itself is not memory heavy. The 8 GB figure refers to your whole system, and a laptop with that much RAM can run several instances as long as your DAW and other plugins leave room.

### How many instances of Magenta 5 can I load in one session?

That depends on your CPU and buffer size more than on the plugin. Modern quad-core machines usually handle a full mix of instances; if you hear dropouts, raise the buffer size or freeze tracks that are already set.

### Does Magenta 5 work in DAWs that only support VST2?

No, the plugin ships as VST3 and AAX, so your DAW needs to support one of those formats. Most current Windows DAWs support VST3, but check your host's plugin format list before buying.

## Notes

Acustica Magenta 5 and Acustica Audio are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. This page is an independent description and is not published by or affiliated with Acustica Audio.