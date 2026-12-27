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
  <b>Droid Stream TV 6.2.3 is out, and 6.1.7 for phones and tablets.</b> Tell us what breaks on <a href="https://t.me/Tordroid_admin">Telegram</a>.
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

Android 9 or newer. On 6.0.x and 6.1.x, the update comes inside the app. **Coming from 5.x?** Install 6.1.7 over it. Like 6.0, it starts fresh: old 5.x data is not carried over. If anything looks wrong, clear the app's data or uninstall and install again.

The newest TV version is [6.2.3](https://github.com/1tordroid/Droid-Stream-Releases/releases/tag/tv-v6.2.3). **Using TV 6.0.2 or older?** It can't update itself: install 6.2.3 once by hand, over the old version. Your data stays.

## What's new in 6.1.7 (phones and tablets)

- **Send and receive links:** a button in Sources and a row in Settings. Send add-ons, M3U playlists, torrents and videos to a TV anywhere, or scan the code a TV shows to get its link on your phone (experimental). The TV needs 6.2.3 or newer.
- **M3U playlists and IPTV accounts** whose address begins with http load now.
- Cast and Connected TVs are easier to find, in Settings under Network.

**New in 6.1.6:**

- **Send links to a TV in another place** (experimental): in Settings > Connected TVs. The TV shows a code, you paste the links on a page, and the person at the TV says yes to each one. The TV needs 6.2.2 or newer.

<p align="center"><img src="assets/screens/send-622.webp" width="820" alt="The real send page, empty: links, an optional message, your name and the code shown on the TV"></p>

**New in 6.1.5:**

- **Downloads keep every audio and subtitle track** in one file; pick the language when you play.
- **Movie collection page**, hold a poster for a **preview**, and **AniList and MyAnimeList** sync.
- **Interface size**, your own **subtitle fonts**, **picture enhancement** and **outside audio files**.
- **Live TV channel order**, add-on **nicknames**, **providers from a file**, and **Usenet** through your own TorBox.
- Faster lists and images, clearer messages, smaller updates.
- Fixes, and security and stability improvements.

**New in 6.1.4:** each library opens as its own Home, "From WebDAV / PikPak / Jellyfin" rows, a folder prompt, and a Filter button on Home.

**New in 6.1.3:** Live Radio music player, YouTube in M3U playlists, a Rotate button in the player and a cleaner Home.

**New in 6.1.2:** See all on the Home row, one genre row from all your sources, torrent downloads, big M3U playlists and kids Home rows.

**New in 6.1.1:** Live Radio, Live TV that opens live, less battery use, and when a video ends in the player.

**New in 6.1.0:** JioTV and free channels on one India tab, your own VPN or proxy, OneDrive and Dropbox, offline voice search in English and Hindi, browser picture-in-picture, and a much smaller download.

**Good to know:** some live channels need a few seconds to settle when they start. YouTube downloads come in up to 1080p, with the original audio. Connect Trakt with your own free Trakt app in Settings > Personal keys & accounts.

All versions since 5.3.3: [CHANGELOG.md](./CHANGELOG.md) · [Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases/latest)

## Droid Stream (Smartphones & Tablets)

Website: **[droidstream.tordroid.com](https://droidstream.tordroid.com/)**

Droid Stream is a player and organiser for sources you add yourself: Stremio add-ons, Nuvio plugins, community providers, live TV playlists, your own servers, torrents, debrid and cloud.

- **Home and search** across all your sources at once, with filters by region and genre and offline voice search in English and Hindi.
- **Player** with VLC as a second engine, subtitles from OpenSubtitles with sync by line, and video rescue: when a video won't play, another player takes over by itself. If nothing works, it tells you why.
- **Live TV and radio** from your M3U and Xtream accounts (with their movies and series), a TV guide with reminders, free channel lists by country, JioTV on the India tab, and your own VPN or proxy for geo-blocked channels.
- **Downloads and torrents** in one manager: play while downloading, magnet links and .torrent files.
- **Debrid and cloud:** TorBox, Real-Debrid, AllDebrid, Premiumize and more, PikPak, Google Drive, OneDrive and Dropbox.
- **Your own servers:** Jellyfin, Emby, Plex, WebDAV, SMB, with their collections on Home.
- **Connected TVs and TV remote:** send a title to Droid Stream TV and control it from your phone. Send add-ons, playlists or videos to a TV in another place (experimental).
- **Profiles and kids profiles**, app lock, and no trackers or analytics.

<p align="center">
  <img src="assets/screens/15-live-radio.webp" width="200" alt="Live Radio: stations of your country in Live TV, with the Radio tab chosen">
  <img src="assets/screens/07-live-tv-india.webp" width="200" alt="Live TV: Indian channels with group, language and quality filters">
  <img src="assets/screens/08-tv-guide-today.webp" width="200" alt="TV guide for today with the current time marked">
  <img src="assets/screens/14-downloads.webp" width="200" alt="Downloads with type and source filters">
  <img src="assets/screens/09-cloud-drives-sheet.webp" width="200" alt="Connect a cloud drive: Google Drive, OneDrive or Dropbox">
  <img src="assets/screens/12-own-vpn-proxy.webp" width="200" alt="Your own VPN and proxy page">
  <img src="assets/screens/13-voice-search.webp" width="200" alt="Voice search settings with English and Hindi speech packs">
  <img src="assets/screens/11-browser-settings.webp" width="200" alt="Browser settings: dark pages, secure connections, ad and tracker blocker">
</p>
<p align="center"><sub>Live Radio · Downloads · Cloud drives · Your own VPN or proxy · Offline voice search · Browser settings. Real screenshots from the app.</sub></p>

## Droid Stream TV

<p align="center">
  <a href="https://droidstream.tordroid.com/tv/"><img src="assets/readme/droid-stream-tv-banner.png" width="640" alt="Droid Stream TV: movies, series, live TV and your own servers on the big screen. Nuvio and Stremio add-ons, plugins and providers."></a>
</p>

Website: **[droidstream.tordroid.com/tv](https://droidstream.tordroid.com/tv/)**

A separate app made for the remote, for Android TV, Google TV and Fire TV. Links go both ways (experimental): a phone anywhere sends add-ons, M3U playlists, torrents and videos to the TV, and the TV shows its own links as text and QR code. Hold OK on a film you were watching, on a server or on a live channel, and choose View link. The pictures are from a real TV.

<p align="center">
  <img src="assets/screens/tv-621-film.webp" width="820" alt="The page of the film Charade: Play, clarity, languages and the servers in one row">
</p>
<table>
  <tr>
    <td width="50%"><img src="assets/screens/tv-621-live.webp" alt="Live TV: channels of India with language and category filters"><br><sub><b>Live TV</b>: channels of your country, by language and category</sub></td>
    <td width="50%"><img src="assets/screens/tv-621-shows.webp" alt="Shows: trending and recommended series"><br><sub><b>Shows</b>: every title once, with the places it comes from</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screens/tv-621-search.webp" alt="Search results for one name, each film once with its year"><br><sub><b>Search</b>: one question to all your sources</sub></td>
    <td><img src="assets/screens/tv-621-anime.webp" alt="Anime: trending titles and more to watch"><br><sub><b>Anime</b>: a place of its own</sub></td>
  </tr>
</table>

### All your sources. One smart app.

This is what makes Droid Stream different: community providers, Stremio add-ons and Nuvio plugins are not lists beside each other. One bridge joins them, together with torrents, PikPak, your own servers and Live TV. Search, Home, the player, subtitles and Live TV all work with every one of them.

- **No doubles.** A film that five sources have is one card, and the same torrent is listed once.
- **It learns your TV.** The app remembers which source is quick and right on your TV and asks that one earlier next time.
- **It does not give up.** When a server stops, the next one goes on at the same place, whichever source it comes from.
- **Your language and your country first**, looked for across all of them: for films, series, subtitles and Live TV.
- **Something wrong?** Say it in the player with one press, and the app goes to a better server and remembers it.

### What it can do

| | |
|---|---|
| **Find** | One Home from all your providers and add-ons. One search over all of them, with a clarity filter. Voice search with the remote. |
| **Play** | 1080p as the standard, 4K when you choose it, at the video's own frame rate. If a server fails, the next one goes on at the same place. Skip intro, recap and credits. |
| **Your language** | Sound in your language first, looked for while the film plays. Subtitles for every video, best match first, with your own look and timing. |
| **Sources** | Community providers, Nuvio plugins, Stremio add-ons, and torrents from eleven sites with size, language and how many share them. |
| **Live TV** | Free channels of your country, JioTV with the channels that play for everybody first, your own order, your own M3U link, Tvheadend, several languages at once. |
| **Your own files** | One Library for PikPak, WebDAV, Jellyfin and Emby, each title once, with your clips under My videos. |
| **Goes on where you stopped** | Continue watching, with Trakt and AniList. |
| **New episodes** | A calendar of your shows, by day. |
| **Every TV** | Light mode is on from the start: less runs at the same time, and every function stays. |
| **Your way** | Your own remote keys for films and Live TV, game controllers, your own VPN config or proxy, Show 18+ off at first. |

<sub>Works with Stremio add-ons, Nuvio and community providers. App names are used only to identify them. Droid Stream is not affiliated with any service or app named here, and it does not host any content. On the first start, Droid Stream TV downloads the [community provider list](https://github.com/vega-org/vega-providers) and sets up its providers. They are made and run by their authors, not by Tordroid, and you can remove any of them under Library, Add more.</sub>

## More from Tordroid

Two small helpers for your TV. Each works on its own, and they fit well with Droid Stream TV.

- **[Tordroid CleanYourTV](https://github.com/1tordroid/Tordroid-CleanYourTV)**: a clean home screen without ads for Android TV and Google TV. The remote's Home, YouTube, Settings and volume buttons keep working.
- **[Tordroid Remote Mapper](https://github.com/1tordroid/Tordroid-Remote-Mapper)**: choose what a remote button opens. For example, the Xiaomi TV+ button can open Live TV in Droid Stream TV.

All apps: **[tordroid.com](https://tordroid.com/)**

## Safety for families

- **Kids profiles need a parental PIN.** Before you can make a kids profile, put a PIN on your own profile. That PIN keeps children from switching back to it.
- **18+ is filtered on kids profiles.** Home, search and Live TV leave out titles and sources marked 18+, titles rated above 12 and adult groups. Torrents, Settings and sign-ins are closed there. Switching to a kids profile closes the open video. Most sources send no age rating in their lists, so some titles for older viewers can still appear. You can mark any source as 18+ yourself. Taking the mark off needs the PIN.
- **For ages 13 and up.** Droid Stream is for people aged 13 or older. A child under 13 may use it only on a kids profile that a parent or guardian sets up.
- **Setting a PIN.** On the Who's watching? screen, tap Manage profiles, open your profile, tap Set PIN and choose 4 digits. Then add a profile for your child and turn on Kids profile.
- **About third-party sources.** Droid Stream hosts no media. Sources are made by other people, and their age labels can be missing or wrong; a title with no rating is shown. Add sources from your own profile, check what they offer, and mark anything adult as 18+.

## Version history

32 versions since November 2026, and counting.

- [**TV 6.2.3**](./CHANGELOG.md#tv-623) · View link with OK, links in both directions, http playlists
- [**6.1.7**](./CHANGELOG.md#617) · Send and receive links, http playlists
- [**TV 6.2.2**](./CHANGELOG.md#tv-622) · Send links to a TV in another place (experimental)
- [**6.1.6**](./CHANGELOG.md#616) · Send links to a TV in another place (experimental)
- [**TV 6.2.1**](./CHANGELOG.md#tv-621) · Skip intro, "Something wrong?", your country leads everywhere, episode calendar
- [**TV 6.2.0**](./CHANGELOG.md#tv-620) · Subtitles for every video, torrents from eleven sites, Light mode, your own country's language first
- [**TV 6.1.9**](./CHANGELOG.md#tv-619) · New look, faster torrents and PikPak, one Library for everything you own
- [**TV 6.1.8**](./CHANGELOG.md#tv-618) · One search asks every source, next episode by itself
- [**TV 6.1.7**](./CHANGELOG.md#tv-617) · Down no longer ends the film
- [**TV 6.1.6**](./CHANGELOG.md#tv-616) · One Home from all providers, faster start, servers in the player
- [**6.1.5**](./CHANGELOG.md#615) · Every track in downloads, collections, interface size
- [**6.1.4**](./CHANGELOG.md#614) · Libraries as Home, folder prompt, Filter button
- [**6.1.3**](./CHANGELOG.md#613) · Radio music player, YouTube in M3U, Rotate button
- [**6.1.2**](./CHANGELOG.md#612) · Download torrents, big M3U lists, kids rows
- [**6.1.1**](./CHANGELOG.md#611) · Live Radio, smoother live TV, less battery
- [**6.1.0**](./CHANGELOG.md#610) · Your own VPN, cloud drives, offline voice search
- [**6.0.2**](./CHANGELOG.md#602) · First TV app, pair your phone with the TV

<details>
<summary>Older versions</summary>

- [**6.0.1**](./CHANGELOG.md#601) · Safer streams, better video rescue
- [**6.0.0**](./CHANGELOG.md#600) · A completely new app
- [**5.9.12**](./CHANGELOG.md#5912) · Faster start, new subtitle menu
- [**5.9.11**](./CHANGELOG.md#5911) · All sources on one Home
- [**5.9.10**](./CHANGELOG.md#5910) · Updates download in the background
- [**5.9.9**](./CHANGELOG.md#599) · A new Home with filters and tabs
- [**5.8.1**](./CHANGELOG.md#581) · New episode alerts
- [**5.8.0**](./CHANGELOG.md#580) · Live TV no longer freezes
- [**5.7.1**](./CHANGELOG.md#571) · Torrent engine update
- [**5.7.0**](./CHANGELOG.md#570) · TV guide, night mode, season downloads
- [**5.6.1**](./CHANGELOG.md#561) · Watch torrents online
- [**5.6.0**](./CHANGELOG.md#560) · Skip intro, Trakt and Simkl
- [**5.5.0**](./CHANGELOG.md#550) · Live TV and a poster library
- [**5.4.0**](./CHANGELOG.md#540) · Smaller app
- [**5.3.4**](./CHANGELOG.md#534) · Torrents, debrid and home servers
- [**5.3.3**](./CHANGELOG.md#533) · Cloud files in Library

</details>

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
> Droid Stream does not host, store or provide any media content. In the phone and tablet app you add your own sources; the TV app sets up the community provider list on its first start, as described above. You are responsible for using sources lawfully. It is not affiliated with any third-party service named here; all trademarks belong to their owners.

[About](https://droidstream.tordroid.com/about/) · [Privacy](https://droidstream.tordroid.com/privacy/) · [Terms](https://droidstream.tordroid.com/terms/) · [Disclaimer and DMCA](https://droidstream.tordroid.com/disclaimer/) · [Credits](./CREDITS.md)

Copyright (c) 2026 Tordroid. All rights reserved. See [LICENSE](./LICENSE).
