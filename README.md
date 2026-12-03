<h1 align="center">Newfangled Pendulate - Generative Wavetable Synthesizer Plugin on Windows 10/11</h1>

<p align="center"><i>Newfangled Pendulate is a software synthesizer that generates its tones from a swinging pendulum rather than a fixed oscillator waveform. Producers of electronic music use it when they want sounds that drift and evolve on their own instead of repeating exactly. It runs as a plugin inside a digital audio workstation on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Newfangled Pendulate on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://owlbuild766.github.io/newfangled-pendulate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Newfangled Pendulate

Newfangled Pendulate is a generative wavetable synthesizer plugin made by Newfangled Audio. Unlike a conventional synth where you pick a waveform and shape it by hand, Pendulate drives its oscillator with a simulated pendulum, so the timbre keeps moving in ways you did not directly draw. A second layer called the chaos engine pushes that motion further, adding controlled instability that turns simple tones into shifting, breathing textures.

The plugin was built for people who write electronic music in a DAW and want sounds that feel alive without endless manual automation. On Windows it installs as a VST3 instrument, loads into hosts such as Ableton Live, FL Studio, Bitwig, Cubase, and Reaper, and stores its patches as presets you can browse from inside the plugin window. It sits alongside your other instruments and effects in the same project, and its modulation routing is handled by dragging sources onto targets rather than filling in menus.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280 x 720 | 1920 x 1080 |
| Storage | 500 MB free | 1 GB free on an SSD |
| Host | VST3-compatible DAW | 64-bit DAW with MPE support |

## What It Does

* Generates wavetable tones whose shape is driven by a pendulum model rather than a static waveform.
* Modulates oscillator parameters continuously so the sound moves while a note is held.
* Runs a chaos engine that adds controlled, repeatable instability to the generated signal.
* Accepts MPE input so per-note pitch bend, pressure, and slide shape each note independently.
* Routes modulation by dragging a source onto a destination control inside the plugin window.
* Saves and recalls patches as presets that load with your DAW project.
* Runs as a VST3 instrument inside a compatible digital audio workstation on Windows.

## Why It's Useful

Most synthesizers give you a waveform and expect you to sculpt it. That works well for leads and basses, but it can feel stiff when you want a pad or texture that never sits still. Pendulate removes that step by making motion part of the sound itself, so a single held note keeps changing without you drawing automation curves across the whole arrangement.

The chaos engine is useful when a patch sounds too clean or too obviously looped. Small amounts of instability on pitch, filter, or wavetable position make a sound sit differently in a mix, and because the engine is part of the instrument you can dial it in and save it as a preset rather than rebuilding a chain of effects every session.

Drag-and-drop modulation routing saves time during sound design. Instead of opening a matrix and choosing source and destination from lists, you drag an LFO or envelope straight onto the knob you want it to move. If you already work with hardware-style synths, the layout will feel familiar, and if you use MPE controllers the per-note expression means a single patch responds to how hard and where you press.

## Getting Started

1. Run the installer and let it place the VST3 file in the standard Windows VST3 folder, then restart your DAW so it rescans plugins.
2. Open your DAW, add Pendulate as an instrument track, and confirm the plugin window appears.
3. Click through a few factory presets in the browser to hear the range of the instrument before editing anything.
4. Drag an LFO source onto the wavetable position control to hear modulation happen, then adjust the depth to taste.
5. Turn up the chaos engine slightly and play a held note to confirm the sound moves on its own.
6. Save your edited patch as a user preset so it appears in the browser next session.

## Common Tasks

**Build a slowly evolving pad.** Load a wavetable preset, drag a slow LFO onto wavetable position, and raise the chaos amount a little. Hold a chord and let it run; the movement continues without automation.

**Set up an MPE controller.** Enable MPE in your DAW's track settings, then play softly and press harder on individual notes. Pendulate responds per note, so pitch and pressure affect only the note you touch.

**Route an envelope to the filter.** Drag the envelope source onto the filter cutoff knob and play a note to hear the sweep. Adjust the envelope attack and release to change how quickly the sweep opens and closes.

**Save a patch for a project.** Tweak the sound until it fits the track, then use the preset save option in the plugin window and give it a name. The preset loads with the project the next time you open it.

## FAQ

### Does Pendulate need a separate license manager to authorize?

Authorization is handled through the installer and the vendor's standard registration flow, so you activate the plugin once and it stays authorized on that machine.

### Can I use Pendulate without an MPE controller?

Yes. MPE is optional, and a normal MIDI keyboard plays the instrument with standard velocity and mod wheel control.

### Where does the installer put the VST3 file on Windows?

It goes into the shared VST3 folder that most DAWs scan by default, which is why a DAW restart is usually enough for the plugin to appear.

### Can I load Pendulate patches in other synthesizers?

No, presets are in Pendulate's own format and only load inside Pendulate itself.

## Notes

Newfangled Pendulate is a product of Newfangled Audio. Windows, VST3, and the DAW names mentioned are trademarks of their respective owners. Feature availability and system behavior may differ between plugin versions.