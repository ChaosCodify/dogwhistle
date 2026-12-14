# DOGGIE

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/chaoscodify)

A dog whistle for Android. No adverts, no account, nothing to buy.

I looked at the whistle apps that are already out there, and most of them put an
ad in front of the one button you came for. This one opens on a slider and a
play button.

## Download

Grab `Dogwhistle-debug.apk` from [Releases](https://github.com/ChaosCodify/dogwhistle/releases/tag/v1.0)
and open it on the phone. Android will warn you about installing an app that is
not from the Play Store. That is expected.

The file is a debug build, so it is bigger than it needs to be. It works.

## What it does

**Whistle**
- A frequency slider from 100 Hz to 25,000 Hz. Most people stop hearing around
  16,000 Hz, which is where it starts.
- An output level from −40 dB to 0 dB, marked *dog-safe* at the top.
- Three waveforms: sine, square and saw. Sine is the smooth one.
- Pulse: off, slow or fast.
- Auto-stop: off, 5, 10 or 30 seconds.
- Play by holding the button, or switch to toggle mode and tap once.

**Clicker** — for training.

**Presets** — save the settings you use, name them, tap to load, delete the ones
you do not want.

**Guide** — what the frequencies and the levels do.

**Debug** — a log, for when something sounds wrong.

The tone is made on the phone itself. Nothing is downloaded or streamed.

**Keep it short and quiet.** Start low, and do not hold a high tone near your own
ear.

## Build

Capacitor 6 and a plain HTML front end. You need Node and Android Studio.

```sh
npm install
npx cap sync
npm run build:debug      # android/gradlew.bat assembleDebug
npm run open:android     # open the project in Android Studio
```

## Licence

This repository has no licence file yet. Ask before you reuse the code.
