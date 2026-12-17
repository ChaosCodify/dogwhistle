# Fetch

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/chaoscodify)

A dog whistle and clicker for Android, and for any phone browser. No adverts, no
account, nothing to buy.

I looked at the whistle apps that are already out there, and most of them put an
ad in front of the one button you came for. This one opens on a play button.

## Try it in a browser

The web build is live at
[chaoscodify.github.io/dogwhistle](https://chaoscodify.github.io/dogwhistle/).

## Download

Grab `Fetch-1.1.1.apk` from [Releases](https://github.com/ChaosCodify/dogwhistle/releases/latest)
and open it on the phone. Android will warn you about installing an app that is
not from the Play Store. That is expected.

The file is a signed release build. The package id changed with Fetch, so this
installs as a new app. Remove the old DOGGIE build if you still have it.

## What it does

**Tone**
- A frequency slider from 100 Hz to 25,000 Hz on a log scale, so the low tones
  are easy to pick. Most people stop hearing around 16,000 Hz, which is where it
  starts.
- An output level from −40 dB to 0 dB, capped at half gain.
- Three waveforms: sine, square and saw. Sine is the smooth one.
- Pattern: steady, pulse or double tap.
- Auto-stop: off, 5, 10 or 30 seconds.
- Hold to play, or switch to toggle and tap once.
- A preset strip under the play button, so your saved tones are one tap away.

**Clicker** — four sounds, a volume slider and a click counter.

**Presets** — save the full tone, name it, tap to load, delete the ones you do
not want.

**Guide** — what the frequencies and the levels do.

**Info** — system data and an error log, behind the button at the top right.

Your settings and presets stay on the device. The tone is made on the phone
itself. Nothing is downloaded or streamed.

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

The web app is the `www` folder. Push to `main` and the GitHub Actions workflow
in `.github/workflows/pages.yml` publishes it to GitHub Pages.

## Licence

This repository has no licence file yet. Ask before you reuse the code.
