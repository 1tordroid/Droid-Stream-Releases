<p align="center">
  <a href="https://droidstream.tordroid.com/"><img src="assets/readme/droid-stream-banner.png" width="720" alt="Droid Stream: movies, series, live TV and your own servers, in one player. Nuvio and Stremio add-ons, plugins and providers."></a>
</p>

<p align="center">
  <a href="https://github.com/1tordroid/Droid-Stream-Releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/1tordroid/Droid-Stream-Releases?label=latest&color=e8b54a&style=for-the-badge"></a>
  <img alt="Android 9+" src="https://img.shields.io/badge/Android-9%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <a href="https://droidstream.tordroid.com/"><img alt="Website" src="https://img.shields.io/badge/website-droidstream.tordroid.com-e8b54a?style=for-the-badge"></a>
  <a href="https://github.com/1tordroid/Droid-Stream-Releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/1tordroid/Droid-Stream-Releases/total?label=downloads&color=e8b54a&style=for-the-badge"></a>
</p>

<p align="center">
  <b>Droid Stream 6.1.0 is out for phones and tablets.</b> Droid Stream TV stays on 6.0.2 until TV 6.1. Tell us what breaks on <a href="https://t.me/Tordroid_admin">Telegram</a>.
</p>

<p align="center">
  <a href="https://droidstream.tordroid.com/">Website: phones and tablets</a> ·
  <a href="https://droidstream.tordroid.com/tv/">Website: TV</a> ·
  <a href="https://github.com/1tordroid/Droid-Stream-Releases/releases/latest">Download</a> ·
  <a href="./FEATURES.md">Features</a> ·
  <a href="./GUIDE.md">Guide</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="./CREDITS.md">Credits</a> ·
  <a href="https://t.me/Tordroid_admin">Telegram</a>
</p>

> This repository holds the **official releases** of Droid Stream: APKs, checksums, release notes and images. It contains no source code.

## Download

Get the newest version from **[Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases/latest)** or the website.

| Device | File |
|---|---|
| Most phones and tablets | `Droid-Stream-<version>-arm64-v8a-release.apk` |
| Older 32-bit phones | `Droid-Stream-<version>-armeabi-v7a-release.apk` |
| Not sure | `Droid-Stream-<version>-universal-release.apk` |
| Android TV, Google TV, Fire TV (most) | `Droid-Stream-TV-<version>-arm64-v8a-release.apk` |
| Older or 32-bit TVs and sticks | `Droid-Stream-TV-<version>-armeabi-v7a-release.apk` |

Android 9 or newer. On 6.0.x, the update comes inside the app. **Coming from 5.x?** Install 6.1.0 over it. Like 6.0, it starts fresh: old 5.x data is not carried over. If anything looks wrong, clear the app's data or uninstall and install again.

The TV files in the table are Droid Stream TV 6.0.2 until TV 6.1 is released.

## What's new in 6.1.0 (phones and tablets)

- **India + Jio on one Live TV tab:** with India as your country, the India tab also shows your signed-in JioTV channels. A channel found in several places becomes one row and plays whichever copy starts fastest.
- **Tidier Live TV tabs:** Favourites, Recent, your country and All playlists.
- **Your own VPN or proxy:** add a WireGuard config or a proxy and choose what uses it. Geo-blocked channels show under "Needs a VPN" instead of disappearing.
- **Live TV looks after itself:** background list updates, a "Currently dead" list with reasons and Retry, and TV guides for many more countries.
- **Cloud drives:** OneDrive, Dropbox and Box join Google Drive. Trakt signs in with a short code.
- **Offline voice search** in English and Hindi, in every search box.
- **Browser picture-in-picture,** shareable download links and subtitle sync by picking a line.
- **Plex:** smaller copies made by your Plex server, and a Plex Home user per profile.
- A much smaller download, many fixes, and security and stability improvements.

Full list: [CHANGELOG.md](./CHANGELOG.md) · [Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases/latest)

## Droid Stream (Smartphones & Tablets)

Website: **[droidstream.tordroid.com](https://droidstream.tordroid.com/)**

Droid Stream is a player and organiser for sources you add yourself: Stremio add-ons, Nuvio plugins, community providers, live TV playlists, your own servers, torrents, debrid and cloud.

- **Home and search** across all your sources at once, with filters by region and genre and offline voice search in English and Hindi.
- **Player** with VLC as a second engine, subtitles from OpenSubtitles with sync by line, and video rescue: when a video won't play, another player takes over by itself. If nothing works, it tells you why.
- **Live TV** from your M3U and Xtream accounts (with their movies and series), a TV guide with reminders, free channel lists by country, JioTV on the India tab, and your own VPN or proxy for geo-blocked channels.
- **Downloads and torrents** in one manager: play while downloading, magnet links and .torrent files.
- **Debrid and cloud:** TorBox, Real-Debrid, AllDebrid, Premiumize and more, PikPak, Google Drive, OneDrive, Dropbox and Box.
- **Your own servers:** Jellyfin, Emby, Plex, WebDAV, SMB, with their collections on Home.
- **Connected TVs and TV remote:** send a title to Droid Stream TV and control it from your phone.
- **Profiles and kids profiles**, app lock, and no trackers or analytics.

<!-- TODO-SCREENSHOT (6.1.0): replace assets/screens/ with real OP12 RC6 captures: India tab with Jio channels, Live TV tab row, Needs a VPN / Currently dead, cloud drives with OneDrive/Dropbox/Box, browser picture-in-picture, offline voice search. Update the alt texts and the caption line below. -->
<p align="center">
  <img src="assets/screens/06-live-tv-guide-reminder.webp" width="200" alt="TV guide with now and next and a reminder set">
  <img src="assets/screens/06b-live-tv-channels.webp" width="200" alt="Live TV with free channels, groups and quality badges">
  <img src="assets/screens/09-cloud-drives-sheet.webp" width="200" alt="Connect a cloud drive">
  <img src="assets/screens/11-browser-cookie-banners-tracking.webp" width="200" alt="Browser settings: skip tracking redirects and hide cookie banners">
</p>
<p align="center"><sub>Live TV guide with reminders · Free live channels · Cloud drives · Built-in browser without cookie banners</sub></p>

## Droid Stream TV

<p align="center">
  <a href="https://droidstream.tordroid.com/tv/"><img src="assets/readme/droid-stream-tv-banner.png" width="640" alt="Droid Stream TV: movies, series, live TV and your own servers on the big screen. Nuvio and Stremio add-ons, plugins and providers."></a>
</p>

Website: **[droidstream.tordroid.com/tv](https://droidstream.tordroid.com/tv/)**

A separate app made for the remote, for Android TV, Google TV and Fire TV.

- Home, Movies, Shows, Anime, Live TV and PikPak, with your add-ons and providers.
- Jellyfin and Emby apps can play on the TV, your own Tvheadend server for Live TV, and send to aria2.
- 4K playback at the video's frame rate, game controllers and your own remote keys.
- Voice search in English, Hindi and Hinglish.

<sub>Works with Stremio add-ons, Nuvio and community providers. App names are used only to identify them. Droid Stream is not affiliated with any service or app named here, and it does not host or provide any content: you add every source yourself.</sub>

## Safety for families

- **Kids profiles need a parental PIN.** Before you can make a kids profile, put a PIN on your own profile. That PIN keeps children from switching back to it.
- **18+ stays hidden on kids profiles.** Titles and sources marked 18+ do not show there, and neither do titles rated above 12, adult Live TV groups, Torrents, Settings or sign-ins. You can mark any source as 18+ yourself. Taking the mark off needs the PIN.
- **For ages 13 and up.** Droid Stream is for people aged 13 or older. A child under 13 may use it only on a kids profile that a parent or guardian sets up.
- **Setting a PIN.** On the Who's watching? screen, tap Manage profiles, open your profile, tap Set PIN and choose 4 digits. Then add a profile for your child and turn on Kids profile.
- **About third-party sources.** Droid Stream hosts no media and provides no add-ons. Sources are made by other people, and their age labels can be missing or wrong; a title with no rating is shown. Add sources from your own profile, check what they offer, and mark anything adult as 18+.

## Is this download genuine?

Only download from this page or [droidstream.tordroid.com](https://droidstream.tordroid.com/), never from other sites, mirrors, groups or file-sharing links.

- **Signing certificate (SHA-256):** `76fb06dd1d36edb89ce3ed058c5c520bffcb36eb2667b4707b487138f650d2be`
- **Check before installing:** `apksigner verify --print-certs <file>.apk` must show that value.
- **Checksums:** each release has a `SHA256SUMS` file: `sha256sum -c SHA256SUMS --ignore-missing`.

Full guide: [VERIFY.md](./VERIFY.md) · [Verify your download](https://droidstream.tordroid.com/verify/)

## Help

Report problems in [Issues](https://github.com/1tordroid/Droid-Stream-Releases/issues) or on Telegram: https://t.me/Tordroid_admin

## Legal

> [!IMPORTANT]
> Droid Stream does not host, store or provide any media content. You add your own sources and are responsible for using them lawfully. It is not affiliated with any third-party service named here; all trademarks belong to their owners.

[About](https://droidstream.tordroid.com/about/) · [Privacy](https://droidstream.tordroid.com/privacy/) · [Terms](https://droidstream.tordroid.com/terms/) · [Disclaimer and DMCA](https://droidstream.tordroid.com/disclaimer/) · [Credits](./CREDITS.md)

Copyright (c) 2026 Tordroid. All rights reserved. See [LICENSE](./LICENSE).
