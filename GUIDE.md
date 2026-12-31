# Droid Stream guide

A short guide for Droid Stream (Smartphones & Tablets) 6.1.10. More step-by-step guides are on the website: [droidstream.tordroid.com/guides](https://droidstream.tordroid.com/guides/).

## 1. Pick the right file

| Device | File |
|---|---|
| Most phones and tablets | `Droid-Stream-<version>-arm64-v8a-release.apk` |
| Older 32-bit phones | `Droid-Stream-<version>-armeabi-v7a-release.apk` |
| Not sure | `Droid-Stream-<version>-universal-release.apk` |

Choose by the Android your device runs, not by its CPU: a 64-bit CPU can still run 32-bit Android. The universal file works on both.

## 2. Install or update

- **New install:** download the APK from [Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases/latest), open it and allow installing from your browser or file manager when Android asks.
- **On 6.0.x and 6.1.x:** the update comes inside the app. Tap Update when it shows.
- **Coming from 5.x:** install 6.1.10 over the old app. It starts fresh: old 5.x data is not carried over. If anything looks wrong, clear the app's data or uninstall and install again.
- You will be asked to accept the updated Terms once.

Want to check your download first? See [VERIFY.md](./VERIFY.md).

## 3. Add your sources

Droid Stream comes with no sources. Open Home, tap the menu button and choose Add sources to add Stremio add-ons, Nuvio plugins or community providers you trust. Home and search then show all of them together.

**Coming from another app?** Open Sources > Send and receive links and choose Move your add-ons. It brings them over from your Stremio account, a Nuvio backup or any list of links, shows what it found and adds it in one tap. Your Stremio email and password go to Stremio only, are used once and are not saved.

## 4. Live TV

- Open Live TV and pick your country from its tab. Favourites and Recent sit next to it.
- Add your own M3U playlist or Xtream account with Add playlist, or add a Jellyfin, Emby or Plex server there.
- In India, sign in to JioTV to see your Jio channels on the India tab next to the free ones.
- Channels under "Needs a VPN" are geo-blocked. Add your own WireGuard config or proxy in Settings > Network > "Your own VPN and proxy". Everything in the app then uses it; Jio TV stays outside unless you turn it on, and devices on your home network are reached directly. When it is not connected, a note says so and after a few seconds the app goes on without it. Your own internet address is then visible, also to torrents. It is used again by itself once it is back. An HTTP proxy cannot carry torrents, eD2k or FTP downloads: torrents go on without it and a note says so, while eD2k and FTP downloads stop as long as it is on. WireGuard or a SOCKS5 proxy carries all three.

## 5. Cloud drives and accounts

- Files > add a cloud drive: Google Drive, OneDrive or Dropbox.
- Trakt: connect it with your own free Trakt app in Settings > Personal keys & accounts. Simkl and AniList sign in from Settings.

## 6. Voice search

Tap the mic in any search box. The first time, download the English or Hindi speech pack. After that, voice search works offline. Manage packs in Settings > Voice search.

## 7. Links between your phone and your TV

**From a phone or computer to a TV, also one in another place (experimental)**

1. On the TV open Settings, Send and receive links, and press Receive links. The same button stands in Search beside Play a link. The TV shows a QR code with a short code under it.
2. Whoever has the code opens send.tordroid.com/send. In the phone app: Sources, Send and receive links, Send to a TV.
3. Type the code and paste one or more links: Stremio add-ons, Nuvio plugin lists, M3U playlists, torrents (magnet links or .torrent files) or videos.
4. The TV asks about each link before it adds or plays anything. A code works once, for ten minutes.

**From the TV to a phone: hold OK, then View link**

- A film in Continue watching: hold OK, View link. It is the link the film last played from.
- One server of a film: open the film, open Servers, hold OK on a server.
- A live channel: hold OK, then View channel link or View playlist link (the M3U list it comes from).
- While something plays: press View link among the player's buttons.
- Your playlists, add-ons and plugin lists: Settings, Send and receive links, Send a link.

The TV shows the link as text and as a QR code. Scan it in the phone app (Sources, Send and receive links, Receive from a TV) or with any camera. A video link also opens in players such as VLC; a magnet link needs a torrent app or Droid Stream.

A link can hold your own sign-in or key, so show it only to people you trust. Links of films often end after some hours. JioTV channels have no link to share.

## 8. The same profile on your phone and TV

Turn on the sync in Settings > Connected TVs. Saved titles and Continue watching then stay the same on your phone and on Droid Stream TV 6.1.6 or newer. It works directly between the two, while both apps are open on the same Wi-Fi.

## 9. Something doesn't play?

Some live channels need a few seconds to settle when they start. That is normal.

The player tells you why, with a short error code. Tap "Copy details" or "Send report" and reach us on [Telegram](https://t.me/Tordroid_admin) or in [Issues](https://github.com/1tordroid/Droid-Stream-Releases/issues).

Droid Stream does not host or provide any content. You add every source yourself and are responsible for using it lawfully.
