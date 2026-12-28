# Vola — DJ library prep for Mac & Windows

**Download the latest release: [Vola 0.1.0](https://github.com/ivan2abel/vola/releases/tag/v0.1.0)**

Vola prepares a DJ library end to end on your own machine: import tracks, analyse them (BPM, beat grid, key, energy, phrase-aware hot cues), clean up duplicates and tags with a guided step-by-step flow, then export to Rekordbox and a club-ready USB. Audio analysis stays on your machine — your music never leaves it.

This repository hosts the **installers only**. Vola is proprietary software and its source code is not published here.

## Download

| Platform | File | SHA-256 |
| --- | --- | --- |
| macOS · Apple silicon | [`Vola-0.1.0-mac-arm64.dmg`](https://github.com/ivan2abel/vola/releases/download/v0.1.0/Vola-0.1.0-mac-arm64.dmg) | `d3900a1d1ac147f490c8f1d162ef07cfde1d625eb197ed2caefadc0a4eb7ffeb` |
| Windows · 64-bit | [`Vola-0.1.0-win-x64.exe`](https://github.com/ivan2abel/vola/releases/download/v0.1.0/Vola-0.1.0-win-x64.exe) | `efe24c9f695a9b7206354f878530e28eece47b4124266e82152b748f69225662` |

Installers are unsigned while Vola has no Apple Developer / Windows signing certificate yet:

- **macOS:** open the DMG and drag Vola to Applications. On first launch, go to System Settings → Privacy & Security → **Open Anyway**.
- **Windows:** run the EXE. On SmartScreen, click **More info → Run anyway**.

Verify a download any time (`shasum -a 256 <file>` on macOS, `Get-FileHash <file> -Algorithm SHA256` on Windows) and compare with the table above.

## What Vola does

One guided flow, in order: **Import → Library → Fix-It → Energy → Duplicates → Convert (optional) → Export → USB.**

- Automatic analysis: BPM and beat grid, musical key, per-track energy level (0–100, shown as stars) and hot cues placed on musical phrases.
- Guided fixes: missing cues, wrong BPM, duplicates (keeper-first, opt-in Trash, “keep both” for separate tracks), messy tags, loudness outliers, USB problems.
- Export to Rekordbox with cues, grid, energy star ratings and genre playlists (verified route). Other DJ software targets are labelled Experimental in-app until read-back verified.
- USB guide for a club-ready stick: format guidance (Vola never formats your drive), Rekordbox sync checklist, pre-flight checks, test-on-a-player list.
- Built-in Assistant chat for help, entirely on-device in the standard build.

Plans (subscriptions only): Local free (50 analyses/month) · Opener $4.99/mo · Headliner $9.99/mo or $99/yr · Label $99/mo or $999/yr. Support and refunds: **hqvola@gmail.com** (full refund within 14 days of a charge).

Rekordbox, Serato, Traktor, Mixxx, and Engine DJ are trademarks of their owners. Vola is not affiliated with them.
