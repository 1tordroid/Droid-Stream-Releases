# Droid Stream guide

A short guide for Droid Stream (Smartphones & Tablets) 6.1.1. More step-by-step guides are on the website: [droidstream.tordroid.com/guides](https://droidstream.tordroid.com/guides/).

## 1. Pick the right file

| Device | File |
|---|---|
| Most phones and tablets | `Droid-Stream-<version>-arm64-v8a-release.apk` |
| Older 32-bit phones | `Droid-Stream-<version>-armeabi-v7a-release.apk` |
| Not sure | `Droid-Stream-<version>-universal-release.apk` |

Choose by the Android your device runs, not by its CPU: a 64-bit CPU can still run 32-bit Android. The universal file works on both.

## 2. Install or update

- **New install:** download the APK from [Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases/latest), open it and allow installing from your browser or file manager when Android asks.
- **On 6.0.x:** the update comes inside the app. Tap Update when it shows.
- **Coming from 5.x:** install 6.1.1 over the old app. It starts fresh: old 5.x data is not carried over. If anything looks wrong, clear the app's data or uninstall and install again.
- You will be asked to accept the updated Terms once.

Want to check your download first? See [VERIFY.md](./VERIFY.md).

## 3. Add your sources

Droid Stream comes with no sources. Open Home, tap the menu button and choose Add sources to add Stremio add-ons, Nuvio plugins or community providers you trust. Home and search then show all of them together.

## 4. Live TV

- Open Live TV and pick your country from its tab. Favourites and Recent sit next to it.
- Add your own M3U playlist or Xtream account with Add playlist, or add a Jellyfin, Emby or Plex server there.
- In India, sign in to JioTV to see your Jio channels on the India tab next to the free ones.
- Channels under "Needs a VPN" are geo-blocked. Add your own WireGuard config or proxy in Settings > Network > "Your own VPN and proxy" and choose which parts of the app use it.

## 5. Cloud drives and accounts

- Files > add a cloud drive: Google Drive, OneDrive or Dropbox.
- Trakt: Trakt sign-in with the built-in button is waiting for Trakt to approve the app. Until then, "Use your own Trakt app" in Settings > Personal keys & accounts works. Simkl and AniList sign in from Settings.

## 6. Voice search

Tap the mic in any search box. The first time, download the English or Hindi speech pack. After that, voice search works offline. Manage packs in Settings > Voice search.

## 7. Something doesn't play?

Known in 6.1.1: some live channels wait for a few seconds in their first half minute, and links that start with rtsp:// are not tested with a real camera yet.

The player tells you why, with a short error code. Tap "Copy details" or "Send report" and reach us on [Telegram](https://t.me/Tordroid_admin) or in [Issues](https://github.com/1tordroid/Droid-Stream-Releases/issues).

Droid Stream does not host or provide any content. You add every source yourself and are responsible for using it lawfully.
