# QBStrum

**English** | [日本語](README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](Resources/license.txt)
[![VST3](https://img.shields.io/badge/VST3-Steinberg-blueviolet)](https://www.steinberg.net/developers/)
[![Windows](https://img.shields.io/badge/OS-Windows-blue)](#)

A **MIDI-based guitar strumming / chord performance helper VST3 plugin**  
designed primarily for **Studio One / Fender Studio Pro**.

![QBStrum UI](docs/image/QBStrum_Main_1.png)

---

## Overview

QBStrum is a guitar performance helper plugin that controls  
**chord selection and strumming / brushing behavior** at the MIDI level.

Chords, voicings, strum direction, brushing, muting,  
arpeggios, and articulations are handled via  
**KeySwitches and parameter controls**.

※ This plugin **does not generate audio**.  
A guitar virtual instrument is required.

---

## System Requirements

- OS: **Windows**
- DAW: **VST3-compatible DAW**
  - Verified: Studio One 7 / Fender Studio Pro 8

- Guitar virtual instrument required  
  - Must support MIDI input (e.g. Ample Guitar series)

---

## Download & Installation

### Steps

1. Download the latest version from **Releases** on the right side of this page.

2. Extract the downloaded zip file.

3. Copy the entire **QBStrum.vst3** folder to your VST3 plugin directory.

#### Example (Windows)

C:\Program Files\Common Files\VST3

---

## Included Preset Files

The zip file includes the following files in the `presets` folder:

| File | Description |
|------|-------------|
| `default.qbs` | Default chord map (JSON format) |
| `QBStrum.pitchlist` | Pitch name definition (note / drum map display) |
| `QBStrum.keyswitch` | KeySwitch definition for chord control |

---

## Resource Files & Locations

### `default.qbs`

- Automatically loaded chord map on first launch  
- User-editable

**Location**
%USERPROFILE%\Documents\VST3 Presets\MinMax\QBStrum\ChordPreset

`%USERPROFILE%` depends on the current Windows user (e.g. `C:\Users\YourName`).

---

### `QBStrum.keyswitch`

- KeySwitch definition for chord control  
- For Studio One

**Location**  
Studio One user preset folder  
`Key Switches`

---

### `QBStrum.pitchlist`

- Note / pitch name display for DAW  
- For Studio One

**Location**  
Studio One user preset folder  
`Pitch Names`

---

## Notes

- QBStrum is designed primarily for **Studio One / Fender Studio Pro**.  
- Other DAWs may load the plugin, but included resource files may not function correctly.

---

## Disclaimer

This software is provided free of charge.  
The author assumes no responsibility for any damages  
arising from the use or inability to use this software.  
The software may be discontinued without notice.

---
## Document
[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-blue)](https://MinMax25.github.io/QBStrum/)
---

## License

MIT License
