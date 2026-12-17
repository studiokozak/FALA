<p align="center">
  <img src="Captures/Studio_Kozak.png" width="500">
</p>

<h1 align="center">FALA</h1>

<p align="center">
  <em>A chorus carried by the wave.</em>
</p>

<p align="center">
  <img src="Captures/FALA_01.png">
</p>

<p align="center">
  <strong>
    <a href="https://github.com/studiokozak/FALA/releases/latest">
      Download Latest Release
    </a>
  </strong>
</p>

---

## Overview

There is a story told in some parts of Poland.

Many years ago, a teenager with more curiosity than money wanted his guitar to sound bigger. Unable to afford the chorus pedals he saw in magazines, he spent his evenings in a small bedroom surrounded by old radios, broken cassette players and a soldering iron that had probably seen better days.
He wasn't trying to invent anything revolutionary. He simply wanted that sound, that strange sense of width and movement that seemed to make a guitar come alive.
Night after night, bits of salvaged electronics found their way onto a piece of perforated board. Components were swapped, wires were moved and more than a few experiments ended in disappointment. Some circuits produced nothing at all. Others produced noises that were interesting, but not particularly musical.

Then one evening, something happened.
A chord rang out and seemed to linger in the room a little longer than it should have. The sound felt wider, deeper and somehow larger than the small amplifier sitting in the corner. The circuit wasn't perfect. It drifted. It hissed a little. It never behaved exactly the same way twice.
That was precisely what made it special.

This is **FALA**.

Named after the Polish word for *wave*, FALA is a vintage-inspired BBD chorus that embraces the character of old analog modulation devices. Gentle instability, subtle saturation, clock imperfections and organic movement combine to create a chorus that feels alive rather than programmed.
It is not a laboratory recreation of any particular pedal.
It is a memory of one.

---

## What's New in 2.0

* New pedal interface
* New tone screw to make the chorus darker or brighter
* Presets with A/B comparison and five factory presets
* More authentic input stage, closer to the original BBD chip
* No more click when switching the chorus on and off
* Speed knob now goes from 0.2 to 5 Hz
* Linux version (VST3 and LV2)

---

## Features

* Vintage-inspired BBD chorus character
* Deep and Shallow modulation modes
* Tone screw to darken or brighten the chorus
* BBD-style input saturation
* Clock drift and modulation instability
* Wow & flutter simulation
* Dynamic noise floor behaviour
* Compander-inspired dynamics
* Low-frequency preservation
* Stereo modulation engine
* 4× oversampled processing
* Click-free on/off switching
* Factory and user presets with A/B comparison
* Photoreal pedal interface, resizable from 100 to 200 %
* VST3 (Windows, macOS & Linux)
* Audio Unit (macOS)
* LV2 (Linux)
* Intel & Apple Silicon support

---

## Controls

Drag a knob up or down to turn it, or use the mouse wheel. Hold Shift for fine adjustments. Double-click a knob to bring it back to its default value.

### SZYBKOŚĆ (Rate)

Controls the speed of the modulation, from 0.2 to 5 Hz, with 1 Hz at noon. The scale printed around the knob shows the real speed.
Slow settings provide gentle movement and width, while faster settings introduce a more obvious chorus effect.

---

### GŁĘBIA (Depth)

Selects between two modulation ranges. Click the switch to go from one to the other.

**Shallow (S)** offers subtle movement suitable for everyday widening.

**Deep (D)** increases the modulation depth for a more dramatic and unmistakably vintage chorus character.

---

### MIESZANIE (Mix)

Blends the dry signal with the processed signal, from 0 to 100 %.
Lower settings provide a touch of movement, while higher settings place the chorus effect more prominently in the mix.

---

### WYJŚCIE (Output)

Adjusts the final output level after processing, from −12 to +12 dB.
Useful for matching levels when comparing different settings.

---

### Tone screw

Between MIESZANIE and WYJŚCIE, a small slotted screw sits at the bottom of a hand-drilled hole, marked only with a tiny low-pass symbol. Turn it like a knob.
To the left the chorus gets darker, to the right it gets brighter. In the middle you get the original FALA sound.
Only the chorus is filtered. Your dry signal is never touched.
In your DAW's automation list, it appears as **Tone**.

---

### Footswitch (Power)

Click the footswitch to engage or bypass the effect. The LED shows when the chorus is on.
Switching is click-free, however fast you stomp.

---

## Presets

<p align="center">
  <img src="Captures/FALA_Presets.png" alt="Preset manager">
</p>

The **preset bar** at the top of the window gives quick access to your presets.
* **◀** and **▶** load the previous or next preset
* Click the **preset name** to open or close the preset manager. An asterisk (**\***) means you changed the settings since loading it.
* The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset (it is greyed out for a factory preset), **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.
* **A** and **B** hold two sets of settings to compare two ideas, and **A>B** (or **B>A**) copies the current settings to the other side

In the **preset manager**, double-click a preset to load it and drag it onto a folder to move it. Factory presets are read-only, **Save As...** stores a copy in your own presets.

FALA comes with five factory presets.

* **INIT** gives you the default settings
* **Aberdeen '91** is a nod to a very famous chorus riff from 1991
* **Subtle Doubler** barely moves and simply thickens the sound
* **Slow Shimmer** is the chorus you forget is there
* **Clean Sparkle** is made for clean guitar and arpeggios

A preset stores the speed, the depth, the mix and the tone screw. The footswitch and the output level are never stored, so loading a preset never turns the effect off or changes your level.

User presets are saved in

* macOS `~/Library/Audio/Presets/Studio Kozak/FALA`
* Windows `%APPDATA%\Studio Kozak\FALA\Presets`
* Linux `~/.config/Studio Kozak/FALA/Presets`

---

## Philosophy

FALA was not designed to be perfect.
The modulation drifts, the clock is not entirely stable. There is a little noise and a little unpredictability.
FALA aims for personality.
Turn a knob.
Play a chord.
Let the wave do the rest.

---

## Typical Applications

FALA may work particularly well on:

* Electric guitar
* Clean guitar arpeggios
* Bass guitar
* Synthesizer pads
* Electric piano
* Strings
* Background vocals
* Entire instrument buses

And occasionally on sources where it has absolutely no business sounding this good.

---

## System Requirements

### Windows

* Windows 10 or later, 64-bit
* VST3 compatible host
* VST3 format

### macOS

* macOS 11 Big Sur or later
* Intel or Apple Silicon
* VST3 and Audio Unit (AU) formats
* Compatible VST3 or Audio Unit host

### Linux

* x86_64 Linux
* Built on Ubuntu 22.04, should work on Ubuntu 22.04 or later
* VST3 and LV2 formats
* Compatible VST3 or LV2 host

---

## Installation

### Windows

Copy:

`FALA.vst3`

to:

`C:\Program Files\Common Files\VST3`

Then restart your DAW.

### macOS

#### VST3 Version

Copy:

`FALA.vst3`

to:

`/Library/Audio/Plug-Ins/VST3`

#### Audio Unit Version

Copy:

`FALA.component`

to:

`/Library/Audio/Plug-Ins/Components`

Then restart your DAW.

### Linux

#### VST3 Version

Copy:

`FALA.vst3`

to:

`~/.vst3`

#### LV2 Version

Copy:

`FALA.lv2`

to:

`~/.lv2`

Then restart your DAW.

---

### macOS Security

FALA is built as a Universal Binary and supports both Intel and Apple Silicon Macs.
It is not signed with an Apple developer certificate, so depending on your macOS security settings, you may need to authorize the plugin manually the first time it is loaded, in **System Settings → Privacy & Security → Allow Anyway**.

If macOS blocks the plugin or your DAW doesn't see it, it's likely stuck in quarantine (macOS flags anything downloaded from the internet this way). To clear it, open Terminal and run the line for the format you installed.

```bash
xattr -cr "/Library/Audio/Plug-Ins/VST3/FALA.vst3"
xattr -cr "/Library/Audio/Plug-Ins/Components/FALA.component"
```

If Terminal answers "Permission denied", add `sudo ` at the start of the line and type your Mac password when asked.

Then restart your DAW.

---

## Upgrading from 1.x

Your songs and presets open as before, and the tone screw starts in the middle, so you get the sound you know.
The speed knob now covers a slightly wider range, so a saved setting may play a little faster, up to 25 % at the top of the knob.

---

## Notes

FALA is intended as a musical modulation effect, not a transparent stereo widener.
If you are looking for perfectly clean, mathematically precise chorus, there are many excellent options available.
FALA was built for those moments when a little instability makes the music more interesting.

Somewhere, perhaps, a teenager is still soldering wires together in a small bedroom.
This plugin is for him.

---

*Stéphan (Studio Kozak)*
