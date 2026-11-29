# Changelog

## Unreleased

### Linux app 0.3.5 / Windows — 2026-11-28

The app is renamed from Free Radio to Internet Radio Turner (the old name counted as a price reference under App Store Guideline 2.3.7). Same app, same station library. The Linux .deb and the Windows zip attached to the v0.3.5 GitHub release are built under the new name. Internal package and file names are unchanged.

Release assets renamed the same day: the Linux download is `internet-radio-turner_0.3.5_all.deb` and the Windows download is `InternetRadioTurner-windows.zip` (unzips to InternetRadioTurner.exe).

### Linux app 0.3.3 / Cider plugin 0.3.2

DR P6 Beat (TuneIn s45455) plays from DR's own stream, `https://live-icy.dr.dk/A/A29H.mp3`. That address returned MPEG audio from outside Denmark. TuneIn's old `.m3u` links are still followed, and an `http` address is tried again as `https` with port 80 removed. If those fail, a direct stream saved in the library is used. DR P1, P2 Klassisk, P3, P5, P6 Beat, and P8 Jazz are in the library with those verified streams.

### 0.3.2

Internet Radio Turner for Linux is a GTK app in [linux-app/](linux-app/). It plays the same 813-station library and does not need Cider. Favorites are saved in `~/.config/free-radio/favorites.json`. `scripts/build-deb.sh` builds `free-radio_0.3.2_all.deb`.

### 0.3.1

Cider imports `http://127.0.0.1:10767/plugins/local.cider.radio/plugin.js`. The 0.3.0 zip unpacked as a folder named `radio`, so Enable on Cider 4.0.40 failed with "Failed to fetch dynamically imported module". The plugin folder is now `local.cider.radio`. `scripts/install.sh` installs that folder and removes an older `radio` copy of this plugin. The station library is unchanged. `plugin.js` defines `process` when the page does not already have it, which is how the Vue build reads `process.env.NODE_ENV`.

Install instructions cover macOS at `~/Library/Application Support/sh.cider.genten/plugins/local.cider.radio`. These macOS steps have not been retested on a real Mac after the rename.

On Linux the script uses `~/.config/sh.cider.genten/plugins`. It uses the Flatpak folder `~/.var/app/sh.cider.Cider/config/sh.cider.genten/plugins` when that is the Cider data folder already on disk. On Windows, `scripts/install.ps1` uses `%APPDATA%\C2Windows\plugins` when that folder exists and when Cider has not created a data folder yet.

## 0.3.0 / iOS 1.1.1 — 2026-11-14

The Internet Radio Turner library is built into the Cider plugin and the iPhone app. The plugin release stays **0.3.0**. The iPhone app is **1.1.1**.

### Library (813)

- SomaFM 48 (27 instrumental, 21 vocal)
- Radio Browser 68 (54 instrumental, 14 vocal)
- Icecast 10 (1 instrumental, 9 vocal)
- TuneIn 685 (418 instrumental, 267 vocal)
- Venice Classic Radio 2 (VCR Auditorium, VCR Classica+)

Vocal and instrumental stations are in separate groups. Each station stores its source and a homepage. Stream addresses are the broadcaster's own and are not rewritten. TuneIn entries keep their guide id.

News, sports, scanner, and non-English stations from the earlier cleanup were not added back. The eight visualizer channels stay on the Jellyfin server.

Five TuneIn entries in the original instrumental export were the same stations as the main list (PerfectMoods, RMNinstrumental, 181.FM Classical Guitar, Your Classical Peaceful Piano, Nature Radio Rain). One copy of each is kept.

Every direct stream answered, and all 423 TuneIn ids returned a playable address. Calm Radio - Solo Piano timed out once and played on the retry, so it is included. Two Radio Browser stations (Radio Art - Relaxing, Sleep Radio) had no directory uuid; they still play from the saved stream address.

## 0.2.0 — 2026-11-10

SomaFM, the Icecast directory and iptv-org joined TuneIn and Radio Browser in the Cider plugin.

## iOS 1.0 — 2026-11-10

First Internet Radio Turner iPhone build: Radio Browser, TuneIn, SomaFM, Icecast and iptv-org, with favorites and lock-screen playback.

## 0.1.1 — 2026-11-07

First Cider 4 build. Search and play TuneIn and Radio Browser inside Cider.
