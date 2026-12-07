<div align="center">

<img src="assets/icon.png" width="112" alt="Vitar Edit">

# Vitar Edit

**A free video editor that runs entirely in your browser.**
No install. No account. No watermark. Works offline.

[**Open the editor →**](https://tang-software.github.io/capedit/) ·
[**Download the APK**](https://github.com/TANG-software/capedit/releases/latest) ·
[**What is it?**](https://tang-software.github.io/capedit/what-is-vitar-edit.html)

<img src="assets/hero.jpg" width="720" alt="Vitar Edit">

</div>

---

## What it is

Vitar Edit is a complete video editor that lives in a browser tab. You import footage,
cut it on a multi-track timeline, add captions, transitions and overlays, and export
1080p — with nothing uploaded to a server and no account to create.

It was built by **Nirvaan** ([@tangydust](https://github.com/TANG-software)), a
**14-year-old developer in India**, mostly after school. It has been live since
**30 November 2026**. No studio, no funding, no team — one teenager, a browser and a
laptop.

> The brief was simple: a real editor that opens in a browser, works offline, and does
> not ask for anything.

## Why it exists

Every decent editor wants something from you — an account, a subscription, a watermark,
a 300 MB install, or a phone new enough to run it. On a mid-range Android phone on
Indian data, most of them are unusable. So this one is a single page of JavaScript that
opens in two seconds and never asks for a login.

## Features

| | |
|---|---|
| **Multi-track timeline** | Video, overlay, text and audio tracks. Filmstrip thumbnails, audio waveforms, frame-accurate trimming, ripple delete, freeze frame, detach audio |
| **Auto captions** | Whisper compiled to WebAssembly, running **on your device**. Word-level highlighting as it plays, and a full editable transcript |
| **40 transitions** | Fade, slide, wipe, shape, bars, motion and effects families. Independent in and out per clip, adjustable length, six easing curves |
| **Keyframe animation** | Scale, position, rotation, opacity, crop edges, text colour and size |
| **Crop tool** | Eight aspect presets (1:1, 4:5, 9:16, 16:9, 4:3, 3:4, 21:9) or drag the corners on the preview |
| **Picture-in-picture** | A second video track, with draggable crop and offset |
| **Face auto-reframe** | Finds the face and drives the camera so the subject stays centred when the ratio changes |
| **Noise removal** | On-device speech model, plus a high-pass filter and noise gate tuned for hiss and hum |
| **Timeline zoom** | Fit the whole project on screen, zoom to a clip, pinch on a phone, or work at frame level |
| **Export** | 1080p or 720p, MP4 or WebM, optional VE watermark, then download or share straight to any app |
| **Autosave** | The project and your undo history are written to the device every ten seconds. Reload or crash, nothing is lost |

## Where it runs

| Platform | How |
|---|---|
| **Android** | [Download the APK](https://github.com/TANG-software/capedit/releases/latest), or install from Chrome |
| **iPhone / iPad** | Open in Safari → Share → **Add to Home Screen** |
| **Desktop** | Just open the site. It installs as an app from Chrome or Edge |
| **Offline** | After the first load it works with no network at all |

---

## Privacy

**Your footage never leaves your device.** That is the whole design, not a setting.

| | |
|---|---|
| **What we collect** | Nothing. No account, no analytics of ours, no tracking pixels of ours |
| **Where your videos go** | Nowhere. Imported media stays in your browser's local storage |
| **Where projects are saved** | IndexedDB on your own device, with a crash-recovery copy |
| **Captions** | Generated **on your device** by a speech model running in the browser |
| **Noise removal** | Runs **on your device** |
| **Google Drive** | Optional and off by default. If you connect it, files go to **your own** Drive, never to us |
| **Advertising** | Small ads on the home screen fund the project. They never see your video, audio, captions or project files |

The full policy — including exactly what the ad network receives, and what it never
receives — is in [**PRIVACY.md**](PRIVACY.md) and at
[tang-software.github.io/capedit/privacy.html](https://tang-software.github.io/capedit/privacy.html).

---

## How it is built

No framework, no bundler, no build step.

| Layer | What it uses |
|---|---|
| Interface | Plain HTML and CSS, dark theme, three resizable panes |
| Renderer | Canvas 2D, one draw pass per frame, watermark drawn last |
| Timeline | Hand-written, with filmstrip and waveform thumbnails generated on import |
| Audio | Web Audio API — per-clip gain, fades, ducking |
| Storage | IndexedDB for projects, media and edit history |
| Speech | Whisper via transformers.js, ONNX Runtime WebAssembly, all on device |
| Denoise | RNNoise compiled to WebAssembly |
| Install | A service worker and a web app manifest — a PWA, plus an Android APK wrapper |

## Status — honest

Shipped and working: everything in the feature table above.

**Built and tested, not yet connected to the interface:** a faster-than-realtime
WebCodecs exporter, a chroma-key and masking engine, a per-track audio mixer with
ducking, a chainable effects stack with motion blur, speed curves with pitch-corrected
slow motion, and a free stock library (Pexels, Pixabay, Freesound, 117 Google Fonts).

**Not possible in a browser:** ProRes export — the web platform defines five video
codecs and ProRes is not one of them. HDR works only via VP9 Profile 2, encodes at about
7 fps, and plays on YouTube but not in most phone galleries.

## Licence

MIT — use it, fork it, ship it. A link back is appreciated but not required.

<div align="center">
<sub>Built by Nirvaan (@tangydust), 14 · live since 30 November 2026 · not affiliated with CapCut, Adobe, Microsoft or Google</sub>
</div>
