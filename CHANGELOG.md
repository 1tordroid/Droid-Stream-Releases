# Droid Stream changelog

Every Droid Stream release, newest first, with the day it first went out. Every
older release keeps its version, date and notes here.

## TV 6.2.8

Released 31 December 2026

### Improvements
- Old DivX films with wide pixels are shown in their true shape.
- Season packs whose files are only called "Episode 05" or "05 - Title" now play the right episode.
- More websites play: videos on plain http addresses, and sites whose video server asks which page you come from.
- When the internet drops while the Wi-Fi stays on, the TV says so and plays on by itself when it is back.
- About shows Tordroid's GitHub page and website, each with a code for the phone.

### Fixes
- Old DivX films: the picture stays whole when its size is changed while the film is paused, and films wider than 1,000 pixels are drawn evenly.
- Old and damaged film files: stability fixes.
- A film whose link ended after a long pause is asked for again at the same site.
- A cloud's short "being fetched" clip is no longer taken for the film.

## 6.1.10

Released 31 December 2026

### New
- Continue on phone: scan the code the TV app shows (6.2.6 or newer) and the same film or episode goes on at that minute (Settings > Connected TVs).
- Send to PikPak: a button on torrent cards, in downloads and on the loading screen. While PikPak fetches the file, the film can start from another server.
- "Something wrong?" in the player marks a server that brings the wrong film or language and changes to another one. "It was right" takes the mark back.
- While your own VPN or proxy is on, a small sign on every page and in the player says whether it is connected.
- Sign the TV in to AniList and Trakt from your phone, without typing on the TV.
- Clarity is chosen once and stays for every film. On a slow line it steps down, and the app says so.
- The Audio menu says for each of your languages whether it is ready, on another server or not found.
- Providers have a switch, so you can turn one off without removing it.
- Live TV recordings can go to the Download folder.

### Improved
- See all goes on: scroll down and the next titles load. Fewer cartoons stand between the films.
- Live TV: free channels name their language, so choosing Hindi shows all of them and not only a few. A second free list joins the first, and channels without sound go to the back.
- Search finds Hindi names in another spelling, and voice search understands whole sentences such as "play Drishyam 2".
- PikPak files load over several connections.
- Films start faster: when you press Play, the player is already waiting. Quality starts from your line's last speed, kept apart for Wi-Fi and mobile data.
- Films on slow servers stop less often. When every website is too slow, the film goes on from a well shared torrent at the same place.
- Quick taps on forward or back become one jump.
- A torrent that brings nothing gets the next two beside it, and the first with data plays.
- A finished server search is kept for half an hour, so coming back from the player shows the list at once.
- A torrent that an add-on and a site both list is shown once.
- JioTV says which premium channels your plan has.
- Settings search finds Connected TVs.
- Updated libraries.
- Security and stability improvements.

### Fixed
- When one server failed and the app moved on to a torrent, a late error of the first server could stop the torrent (DS-ECONNECT). The torrent plays on now.
- Without internet the app now says "You are offline" instead of a message about the torrent (DS-EMETADATA).
- Old DivX 3 films play, also inside MKV files, and films with wide pixels are shown in their true shape.
- MKV films without an index have a time bar, and you can jump in them. Damaged places are skipped.
- A faulty provider can no longer bring the app down as easily.
- The app says so when your proxy could not be saved or is not ready, instead of closing or staying silent.
- Finished torrents in the app stay when the list of torrents is lost.
- When your own VPN or proxy is not connected, nothing is blocked any more: a note says so and everything goes on without it after a few seconds. Your own internet address is then visible, also to torrents. It is used again by itself once it is back.
- An HTTP proxy can't carry torrents. They no longer wait for it: they go on without it, and a note says so.
- The app no longer closes when the phone cannot save something for a moment. It says so, or tries again later.
- Your own VPN is back faster after the device slept, and the app says that one config works on one device at a time.
- Recordings saved to the Download folder or another folder of the phone play straight from the Recordings page.
- Recordings no longer show up under Missing downloads although they are there.
- Recordings and joined downloads start at 0:00 instead of showing the channel's own clock.
- The best match on a film page skips servers that just failed or that you marked as wrong.
- A film whose name only contains the words you searched for no longer starts in place of the right one.
- A ten-minute piece of a long film makes way for the next server.
- A server you marked as wrong is not started again by itself.
- "Played last" marks the very server you watched, also when an add-on gives all its servers the same name.
- An update of a plugin or provider that does not load is left out, and the working version stays.
- Because you watched also follows films you finished.
- The search box has its full width again on narrow phones.
- The Sources heading of a film is no longer broken over three lines on narrow phones.

## TV 6.2.7

Released 31 December 2026

### Please read first
- Your own VPN or proxy: when it is not connected, the app no longer waits for it. After a few seconds everything goes on without it, and your own internet address is then visible. A note on the screen says so, and the VPN or proxy is used again by itself once it is back.

### Improvements
- Films load up to three minutes ahead, as far as the TV's memory allows.
- A film that keeps stopping on a slow server collects a longer piece first, so it stops less often.
- When every website is too slow, the film goes on from a well shared torrent at the same place. If the torrent brings nothing, the website is back.
- Where torrents cannot play, the TV offers to get the film with PikPak while it goes on.

## TV 6.2.6

Released 30 December 2026

### Please read first
- Your own VPN or proxy: when it is not connected, the app no longer waits for it. After a few seconds everything goes on without it, and your own internet address is then visible. A note on the screen says so, and the VPN or proxy is used again by itself once it is back.

### New
- Edit Home: a button on Home itself moves rows up or down and hides or shows them, Live now included.
- Recommended for you has its own filter: pick genres and languages, and the TV remembers them.
- Live now has a Language button of its own. It is the same setting as in Live TV.
- Better recommendations: a button on Home explains the sign-in to Trakt and AniList and opens it.
- See all goes on: scroll down and the next titles load.
- Continue on phone: a button in the player shows a code. Scan it with the next version of the Droid Stream phone app (6.1.10, not out yet) and the same film or episode goes on at that minute.
- While your own VPN or proxy is on, a small sign on every page and in the player says whether it is connected.

### Improvements
- Action stands right under Recommended for you.
- Fewer cartoons between the films in Recommended for you and in See all. The Anime tab stays as it is.
- Because you watched no longer repeats titles from the rows above.
- Servers left out by your filter: "Show all" is the first card of the row on the film page, and the player has a button for it too.
- Servers in the player lists torrents too, so a running film can change to another one. If that one does not come, the film goes on from the one before.
- PikPak: the TV says so when your PikPak has too little free space for a file.
- Live TV: more channels find their programme guide, Indian ones too, and a guide that is wrong for a channel no longer shows.
- Search: all videos from YouTube stand behind one card, so your add-ons and providers have room.
- Send from another place: when our server is asleep, the TV wakes it and keeps trying instead of giving up.
- A faulty provider can no longer bring the app down as easily.
- A torrent film that is already on the TV is no longer given up while a slow TV still wakes up the torrent engine.
- Servers are found faster: twice as many sources are asked at the same time on TVs with 1.5 GB of memory or more.
- While a film plays, servers that did not work are checked again now and then, so one that is back can take over.
- Websites no longer stand still for ten seconds when one connection hangs.
- A website that answers stands in the server list at once, up to two seconds sooner.
- Films with hundreds of torrents: the server list no longer reads all of their names again at every answer.
- Search: "Moana" and "Hercules" are the films everybody knows, no longer an old series of the same name.
- DivX 3 and its forerunner, the old AVI films from around 2000, now play with their picture.
- Films whose file has no index go on where you left off several seconds sooner.
- Several quick presses of forward or back become one jump, so the film goes on sooner.
- Streams with several qualities start with one that fits your line, as it was last time.
- Films start sooner after Play: the app no longer waits again for servers it already waited for, and a sharper one takes over while the film plays.
- With "Servers" open before the picture, texts no longer lie on top of each other.
- Updated libraries.
- Security and stability improvements.

### Fixed
- The app no longer closes when the TV cannot save something for a moment. It says so, or tries again later.
- A film from your PikPak was refused now and then although the file was right.
- An HTTP proxy can't carry torrents. They no longer wait for it: they go on without it, and a note says so.
- When a film's cloud download fails, the app says why more often: no space, the daily limit, or a paid plan needed.
- Your own VPN is back faster after the device slept, and the app says that one config works on one device at a time.
- Episodes of sites whose list starts in the middle now play the right one, for example long daily shows.
- A film with a longer name and another year no longer starts in place of the one you chose.
- A torrent that holds only a short clip makes way for the next one.
- A site that sends only a one-minute clip instead of the film no longer goes first, and after such a clip a good server that is ready plays at once.
- An old file whose picture the TV cannot show no longer plays as sound only: the next server follows at once.
- Home: the highlight stays in its place while more rows load.
- Home: Back from a row goes to the top of the page.
- Recommended for you and Because you watched now also learn from films you opened from the film catalogue.
- Live now is no longer empty on a new TV.
- Live TV: free channels now name their language, so choosing Hindi shows all of them and not only a few.
- When only torrents have a film, the player says so and plays one with a press, instead of "none has it".
- Other servers, on the page after a failed start, opens the list at once.
- The Servers button in the player shows the real speed of a torrent.
- A film goes on from the very server you watched, also when an add-on gives all its servers the same name.
- Home is complete much sooner after the start: the film catalogue is read in seconds instead of almost a minute.
- Recommended for you says that rows are still loading, instead of that nothing has the chosen genres.
- Your own proxy can be added with the remote again: the question stays under the Add button, and coming down from the switch no longer lands on Remove.
- Clarity and Audio say when your own filter is why something is not found.
- A one-minute sample no longer brings the note that the film plays from another server.

## 6.1.9

Released 28 December 2026

### New
- Films that a site lists under their local name, such as "Kimi no Na wa", are also searched by their English name, so add-ons, plugins and other sites find them too. The site has to name the year.

### Improved
- Daily soaps and other very long shows list all their episodes, also where a source or the film catalogue's first page has only a handful. The added episodes play from your other sources.
- Newer versions of the video player and other building blocks.

### Fixed
- Series: sites that do not say "series" in their search results were left out, so an episode could show no servers although your sites had the show. They are asked now, for exactly the episode you chose.
- Some sites start their episode list in the middle, for example at episode 3063. The app counted from 1 and played a wrong episode. It goes by the number the site gives now.
- A torrent whose video is only a short clip, far smaller than its card says, no longer plays in place of the film. The next server starts. Your own torrent links play at any size.
- The screen no longer goes dark while a slow torrent is starting. That paused the player, and the torrent was given up.
- In some files a stretch of sound with wrong time stamps froze the picture. The film goes on now.

## TV 6.2.5

Released 28 December 2026

### New
- Automatic captions: the TV writes captions from the film's own sound, in Hindi or English, for videos that have none. The button is in the player; it needs a voice pack from Settings, Voice. Sound that goes to the TV as Dolby or DTS cannot be heard by it, and the app says so.
- Sound and picture: a Sound button in the player moves the sound earlier or later, for soundbars, Bluetooth and badly made videos. The TV remembers it for each speaker or headphones.
- TV sound settings open from the player and from Settings, Playback, so sound mode, Dolby and the TV's equalizer are one press away.
- Home rows: Settings, Home rows moves a row up or down or hides it.
- Servers to leave out: in Settings, Playback you can leave out a clarity, cinema recordings or servers that name words of your choice. Nothing is left out unless you choose it, and a film never stands without servers because of it.
- When a film goes on from another server than last time, the player says which one plays now.
- Picture size: a button in the player switches between Fit, Fill the screen and Own size. The TV remembers your choice.
- Channel numbers in Live TV: every channel card shows its number. While a channel plays, type the number on the remote and the TV switches to it.
- Films with a local name are found more often: when the catalogue lists a title under another name, the servers are also asked by that name.

### Improvements
- Home stops working in the background as soon as you leave the app.
- Updated playback and build libraries.
- Security and stability improvements.

## 6.1.8

Released 28 December 2026

### New
- Move your add-ons: bring them over from your Stremio account, a Nuvio backup or any list of links, see what was found and add it in one tap (Sources > Send and receive links).
- Sync a profile with your TV: turn it on in Settings > Connected TVs, and saved titles and Continue watching stay the same on your phone and on Droid Stream for TV 6.1.6 or newer.
- Automatic captions (beta) in English and Hindi, made on the phone, for videos without subtitles.
- "Cached" and "Not cached" badges on streams, so you know before you tap whether your cloud service has the file ready.
- Stream lists show at a glance how fast a server is: lightning for fast, a rain cloud for medium, an hourglass for slow, a skull for one that does not answer. Torrents show it by their seeders, and sources by how they have answered so far. Also new: "Cached only" and "Fast only" filters (Fast only keeps cached streams too), and a short reason when a stream is not ready or a site looks blocked.
- Add your own WireGuard VPN config or proxy and everything in Droid Stream uses it: streams, downloads, torrents and the browser. No VPN permission and no effect on other apps. While it is on but not connected, the app waits instead of going around it. Jio TV stays outside it unless you turn it on, because it works only in India.
- Live TV recordings keep the sound of channels that send it separately, in every language.
- Synced lyrics light up word by word when the lyrics service has the time of each word.
- The video downloader records live streams until they end, in the quality you pick, also when the sound comes separately. Stop and save in Downloads keeps what was recorded so far, also after a pause or when the stream is gone.
- Download a YouTube live stream that has just ended, before YouTube has made the normal video of it.
- Open a Blu-ray folder, and play more rare video and music formats.
- The JioTV Go server page has language and category chips, and says whether the server provides a TV guide.
- Loop channels can be made from a library on your Jellyfin, Emby or Plex server, and a list can be shown on kids profiles, where only videos that pass the kids rules appear.
- Letterboxd import finds films without an IMDb id by their exact name and year, and lists the ones it could not match for certain.
- View log on every installed provider's card shows its latest messages, so you can see why it found nothing.
- Websites can offer an "Add to Droid Stream" link for plugin repositories and provider lists. The app shows the full address and adds it only after you confirm.
- Developer mode (Preferences > Providers) for people who write their own providers: lists and files always come from the source, and each provider's card gets Reinstall from source.
- Free channels by state, region and city: in Live TV, tap your open country tab again and search for a place, or for a country to see its places.
- Sign in to TorBox with a short code or a QR code. Pasting a key still works.
- Stremio add-ons that have a TV guide now fill the Live TV guide, matched to your channels by id and name.
- When a torrent site wants to know that you are human, its row in the search says "Needs a check". Tap Open check, pass it in a window inside the app, and that site is searched again by itself while the other sites keep going.
- A show in your library says how many episodes you have, which are missing and which are not out yet, with a one-tap search for a missing one.
- Fix match has "My own video" for a file that is no film: it loses the film's poster and stands under Other.
- "Forgot PIN?" on a profile that asks for one: confirm with your phone's screen lock and choose a new PIN.
- "Fewest seeders" in Stream preferences hides torrents with too few seeders.
- "Poster size on Home" in Settings: small, normal or large.

### Improved
- Your private videos stay private. The name of an own file that does not look like a film's is never sent to the film catalogue, add-ons, sites, subtitle or tracking services, and it does not appear in notifications, on the lock screen, in widgets or on a TV you cast to.
- In your libraries, home videos stand under Other and never get a film's poster. A film needs a release name, such as "Dangal.2016.1080p.mkv", an ID or an NFO file. "Dangal (2016)" stands among the films, and gets its poster when your device knows the film already. For any other film, open it and use Fix match. Films that have their poster keep it.
- After Fix match says that a video is a film, the other videos of its folder can be looked up in one step.
- Films and shows your Jellyfin, Emby or Plex server has no ID for show the server's own poster.
- Fix match and "My own video" keep your place in Continue watching, on every profile.
- Servers of a provider that has found the film show at once, also while others are still searching.
- Sites that find nothing for a film with its year are asked again by the name alone, so more titles show servers.
- Providers update about every 4 hours on Wi-Fi, also while the app is closed, and as soon as there is a network after an offline start.
- Check now updates your providers right away and says which ones.
- The right sound language plays more often: a sound without a language in the file is no longer taken for English, and names such as "Hindi" count more than a wrong tag.
- Names of sound tracks and subtitles no longer carry extra text from the sites.
- Subtitles only for signs and foreign words are no longer turned on as the full subtitle.
- "Show 18+" is one clear switch for providers and one for Live TV, in place of "Hide 18+ providers" and "Hide adult channels". Your choice is kept.
- Subtitles come by themselves for films and shows, also for titles from sites that give no ID and when only another server has one. A film in a language you do not listen to gets one even when you chose no subtitle language. Switch it off, or let it ask first, under Settings > Languages > Download missing subtitles.
- When a server stops in the middle of a film, the same server goes on with a fresh link. When it has none, all sources are asked again.
- Clearer error messages for cloud accounts, plain icons instead of emojis, and checkbox rows that are easier to tap.
- Leaving the player no longer deletes a streamed torrent, and Continue watching opens it again.
- Torrents that are played fetch the next seconds of the film first, so large films start sooner, and a jump does not wait for the old place.
- Torrents played with Stream on this device stay on the phone for a while. Open the same one again and it continues from what is already downloaded. Torrent options sets how long and how much space.
- Free channel lists load from a second address when the first one does not answer.
- Droid Stream remembers how fast and how reliable each of your sources is. The fast ones are asked first and slow or dead ones last, also after a restart.
- Play best tries cached and direct streams, and never one that is not ready.
- Shared YouTube links show their formats as they arrive.
- Streams marked as not ready warn you before you download them.
- Live channels that open with only a few seconds of video collect a little more before the first picture, so they are less likely to pause right after.
- The video downloader shows the real picture shape of each exact format.
- Jellyfin and Emby videos start with the subtitle your server prefers, unless you chose a subtitle language in the app.
- Watch online asks before it adds a torrent your TorBox does not have ready, and only when no other way works.
- Watch online and the cloud library say plainly when Real-Debrid removed a file for copyright.
- Torrent search results you have already seen stay where they are while more sites answer. Sort again puts the whole list in order.
- Torrent results show leechers next to seeders, and the site list in the search says how long each site took, which ones are slow and which ones gave no answer.

### Fixed
- A torrent with many people sharing it could load for a long time and never show a picture. The parts the player needs first now come first, and a late part is fetched from someone else.
- A link opened from another app while Droid Stream was closed could do nothing. It opens now.
- Live TV no longer closes when a channel list is deleted or refreshed while its channels are checked.
- A server your cloud would first have to fetch starts only when you press it. Speed checks, Play best, the next episode and automatic downloads leave it alone.
- Stopping a library scan, or a folder that cannot be read for a moment, no longer removes titles from the library.
- Titles with a number like a year, such as Blade Runner 2049, are found on your providers.
- Torrent search finds results again on built-in sites that had moved or changed their pages, and the movie rows from torrent sites load again. Sites that are gone are marked "Not reachable" and no longer slow the search.
- JioTV channels that need a Jio premium pack show their TV guide again.
- Home rows from your providers keep their posters when you come back from a title or another app, also on slow internet. They refresh quietly behind the posters.
- A short "not available" clip from a source is no longer saved as the movie. The download says what happened and can be retried, and a partly downloaded movie goes on from where it was.
- Play best on a film starts even when a slow source keeps searching, and no longer opens the player after you left the title page.
- Shuffle and Random episode always end with a video or a message, also when a source never answers.
- The video downloader no longer saves a silent video when a site sends the sound separately. It joins every sound track, your language first, and says so if a finished video has no sound.
- DASH videos (.mpd) found on websites can be downloaded.
- The cast and director names on a title page scroll on one line instead of leaving a big blank area.
- Library files you number yourself ("1.Alien (1979)") and box set names find their posters, and stay in your order.
- Torrents from plugins keep tracker addresses that contain a plus sign, so they find more peers.
- The Lite mode notice at the start no longer says it turned on by itself when you chose the setting.
- Security and stability improvements.
- A video opened from another app no longer plays on a kids profile, and only a main profile can add folders under Library > On this device.

## TV 6.2.4

Released 28 December 2026

### New
- At the first start the TV asks once whether you are 18 or older. With No, titles for adults stay hidden; Show 18+ on Home and in Settings changes it any time.
- Bring your add-ons over from your Stremio account: Settings, Add-ons, From my Stremio account.
- Fewest seeders in Settings, Torrents: torrents with fewer are left out.
- Poster size in Settings, Playback: Small, Normal or Large.

### Improvements
- Show 18+ is on from the start. The switch on Home turns it off, and the choice stays.
- Security and stability improvements.

## TV 6.2.3

Released 27 December 2026

### New
- Send and receive links has a page of its own in Settings, and a button beside Play a link in Search. Receive links shows the QR code; Send a link shows the playlists, add-ons and plugin lists of this TV.
- View link: hold OK on Resume, on a film in Continue watching, on one of the servers of a film or on a live channel, or press View link in the player. The TV shows the link as text and as a QR code, so a phone's camera can take it. For a live channel the TV shows its M3U playlist, too.

### Improvements
- M3U playlists from IPTV providers can be sent to the TV, also with http and the account in the link. For an .m3u8 link the TV asks whether to play it or add it to Live TV.
- Torrents (magnet links and .torrent files) and any playable video can be sent, too. The TV finds out by itself what a link is.

### Fixes
- Settings, Providers no longer closes the app.
- M3U playlists and IPTV accounts whose address begins with http load now.
- A video sent to the TV plays also when you say yes in Settings.

## 6.1.7

Released 27 December 2026

### New
- Send and receive links: a button in Sources beside Paste, and a row in Settings under Network. Send add-ons, M3U playlists, torrents and videos to a TV anywhere, or scan the code a TV shows to get its link on this phone (experimental). The TV needs Droid Stream 6.2.3 or newer.

### Improved
- Cast and Connected TVs stand in Settings under Network now, no longer at the very end.

### Fixed
- M3U playlists and IPTV accounts whose address begins with http load now.

## TV 6.2.2

Released 27 December 2026

### New
- Send links to a TV in another place (experimental). On the TV open Library, Add more, Stremio and Nuvio add-ons, "Send from another place": it shows a QR code with a short code under it. Whoever has the code opens send.tordroid.com/send on any phone or computer and pastes add-ons, plugin lists, playlists or videos. The TV asks about each one before anything is added.

### Fixes
- Library, Add more: the list no longer slides against the row of words above it.

## 6.1.6

Released 27 December 2026

### New
- Send links to a TV in another place (experimental). In Settings > Connected TVs, tap "Send links to a TV far away". The TV shows a code; type it on the page that opens in your browser and paste add-ons, plugin lists, playlists or videos. The person at the TV says yes to each one. The TV needs Droid Stream 6.2.2 or newer.

## TV 6.2.1

Released 26 December 2026

New
- Skip intro, recap and credits. A small button appears during them; OK jumps to the end. Under Settings, Playback it can skip by itself or be turned off.
- "Something wrong?" in the player: say what is wrong (language, film or episode, playing, picture), and the app looks for a better server at once. "It was right" takes it back.
- At the first start the app asks for your country, two sound languages and two subtitle languages. Every country of the world brings its own language, and every language can be picked. If you update, you see the page once, filled in with your own choices. The same five choices stand at the top of Settings, Languages.
- Light mode is on for every TV: less runs at the same time, and every function stays. The first page says so above the country; there and under Settings, Playback you can choose Standard.
- Behind most sources you see where they come from: Nuvio, Stremio or Community.
- Live TV: hold OK on a channel or a category to put it in front.
- Settings, Remote keys tells how a button can open any app: with our free Remote Mapper.
- Episode calendar: a row on Home and a page of its own show when the next episodes of the shows you follow come out. The dates are from TVmaze.
- Styled subtitles (ASS and SSA) keep their fonts, colours and places. A switch turns that off.
- The first trending titles as a row on the home screen of Android TV (Google TV does not show rows of apps); OK opens the title here. The switch is under Settings, TV home screen, beside the one for Continue watching.
- Voice understands whole sentences in English, Hindi and Hinglish: "mujhe Pushpa movie chala do" or "play Pushpa" starts the film when the first find is surely the one, "ye chala do" plays the open page, and "open network settings" opens a page.

Improvements
- Holding Up or Down on the remote scrolls the rows more smoothly.
- A provider that is new in the community list comes by itself. One you remove from now on stays away.
- The source, the year and the language stand under a poster and no longer cover its title.
- The app says when a language is only promised. Servers that promised the wrong one go further back, and a server known to have your language goes first.
- Right after a sign-in to PikPak or WebDAV under Library, Add more, the app asks which folders have your films. One press uses all of them.
- A film that starts small changes to 1080p more often: a sharper server that names no year is tried beside the film and takes over only when it is the very same film in the same language.
- When you leave the app it stops its work and makes room for other apps. When you come back, you are where you left off.
- Films start sooner: Play no longer waits beside a server that is ready, and what was loaded ahead is not loaded a second time.
- "5 sites" instead of "+4" behind a torrent that several sites have.
- Your country and languages count everywhere: Trending, every row of Home, Movies, Shows and Anime, More like this, servers, sound, subtitles and Live TV begin with them. New films and shows from your country lead Trending, wherever you are. The rest comes behind, and part of Recommended changes every day.
- JioTV itself is asked, twice a day, which Premium channels your number has. Those you have stand among the others and come up in Live now on Home, those you do not have never do.
- Torrents you watched stay seven days instead of two, so they go on from what is already there. They take a little more than half of the free storage at most; as the TV fills up, the oldest go first.
- Taking a film off Continue watching deletes what was downloaded of its torrent, too, and it starts from the beginning when you play it again.
- Voice search offers one English, with the accent of your country, and Hindi. What you downloaded can be deleted again with the same button.
- A film you left with the Home button goes on where it was when you open the app again.

Fixes
- Search no longer mixes up films with nearly the same name.
- With several live TV add-ons at once each channel stands once with the links of all of them, and its Hindi and Tamil versions stay apart.
- A source's own notice ("update the app") no longer plays as the film or episode; another server takes over.
- Every page of Settings scrolls: on Remote keys the last buttons could not be reached.
- A live channel no longer shows a time bar or time left, which it does not have.
- A film that is only there in a low quality says so before it starts.
- Names of sources no longer carry little pictures.
- Live TV: the channels everybody with a Jio number can watch stand first. Those that need a JioTV Premium subscription stand at the end under a heading of their own, each with that reason on its card, and the app says that Jio blocks them.
- Hindi shows whose sound is wrongly marked as English start in Hindi again.
- Search keeps films of the same name and year apart by language and poster.
- Files with two or three episodes play for each of their episodes.
- A torrent goes on from what is already downloaded, also when the TV or another app closed Droid Stream while it played.
- Subtitles that set their own place no longer hide behind the player's buttons, in the film or in a file beside it.
- Security and stability improvements.

## TV 6.2.0

Released 25 December 2026

New
- Search stands first in the line under the tabs, on Home, Movies, Shows and Anime.
- The page of a film says which clarity is right for your TV. The clarity you choose stays for every film; the same choice is under Settings, Playback.
- Search has a clarity filter: 4K, 1080p or 720p.
- Subtitles for every video, wherever it comes from. They are looked for by themselves once the picture is there and stand in one list, best match first. Turning one on no longer stops the film.
- Torrents from eleven sites stand beside the servers of a title, with the site's name, size, language and how many share them. Each site has its own switch in Library > Add more.
- Torrentio, TorrentsDB, Comet and Meteor are there from the start.
- More kinds of files play, among them Xvid and Motion JPEG in MOV, MPG and VOB. When a file cannot play, the app says why.
- Show 18+ is a switch now.
- Light mode for TVs with little memory (about 1 GB): MovieBox, Castle and HDHub4u are on from the start. If they do not have a film, the others are asked one by one. You can choose your own at the first start, and All on in Library > Add more ends it.
- Remote keys can be chosen for Live TV, too.

Improvements
- Films from PikPak begin sooner. A picture quality that had to go down comes back when the speed allows it.
- New films on PikPak and WebDAV join the Library by themselves. Beside Refresh stands when it was last read.
- 1080p is the standard on every TV that shows it; 4K plays when you choose it. A film no longer starts in 480p while a sharper one plays as well. If one is ready within the first half minute, a film in less than 720p changes to it once by itself; else the list of servers offers it. When the internet is too slow, the film goes one step down at the same place.
- When the first server shows no picture, the next one found takes over at once.
- Play no longer goes straight back to an old torrent while websites have the film. The first that plays wins.
- A website that answers goes before a torrent that shows no picture after a few seconds, whatever its clarity.
- The servers of a title stand in the list as soon as their site has answered; before, a busy page showed them seconds later.
- Before a server starts it is asked the way the player asks, so links that lead to a web page are left out and good ones are no longer taken for dead.
- Among torrents that enough people share the sharper one starts, and a small one waits for the sites that are still searching.
- A torrent says how many of its people are connected.
- Provider updates arrive within hours instead of half a day. The button in Settings says what was updated.
- A site that finds nothing for a film with its year is asked by the name alone.
- "bahubali" finds Baahubali: single and double vowels count as the same name.
- The same torrent from several sources is listed once.
- Providers and the built-in add-ons are switched on and off with one press and stay in the list.
- A site that is slow is tried another way, and the faster way is remembered.
- All providers, add-ons and plugins are on from the start. A plugin that played other films in our tests is off, and you can switch it on.
- A plugin that brought the wrong film three times is asked only when you press "Check slow servers too". One right film brings it back.
- Your first language is looked for while the film plays, and the app says where it is.
- The question whether to change to your language is smaller and leaves the picture free.
- A new user hears films in the language of the own country first, and Live TV opens with the channels of that country. Both can be changed at any time.
- Films that start small change to a truly sharper server.
- Subtitles stand on the picture without a black box, white with a dark edge. Subtitle look still offers a box.
- The buttons under a film go by themselves after a few seconds, and subtitles stand above them while they show.
- Search by voice opens the speech window of your TV, usually Google's, so it hears the remote's microphone. Speech packs are only needed on a TV without that window.
- More files play: WMV 9 and VC-1. More plain reasons when something is missing.
- Search shows each film once with all its sources; films of the same name show their year or language.
- Server names are shorter and say when the language is not known.

Fixes
- Shows of one name, such as The Office, no longer mix their servers.
- An episode from an archive plays only when it is the right one.
- "Looking for another server" goes as soon as there is a picture.
- Back goes up step by step, from a page to its tab and then to Home. In Settings it closed the app before.
- The player says why it stops instead of closing without a word.
- A start straight on Live TV no longer shows the JioTV sign-in for a moment while you are signed in.
- Season 1 no longer opens a later season, and daily soaps play the right episode by its number.
- Channels of a playlist or a Tvheadend server at home play when they lie on that same server.
- Buttons and cards stand in line with even gaps, and the gold border no longer covers the one beside it.
- A first setup that was interrupted goes on at the next start.
- Removed: "Fit by the sound" in Subtitle timing. It was not reliable enough.
- Security and stability improvements.

## TV 6.1.9

Released 23 December 2026

For Android TV, Google TV and Fire TV. Using TV 6.0.2 or older? It can't update itself: install the newest TV version once by hand, over the old version.

### New
- A new look on every page: glass bars and buttons, larger pictures, and gold only where the remote stands.
- The page of a film or show has its servers in one row: language, quality, size and where each comes from. Under it stands a row of similar titles.
- Every poster says in brackets where it comes from, such as (PikPak) or (Castle TV +2).
- Library is a place of its own. Library Home shows PikPak, your WebDAV server, Jellyfin and Emby together, each title once. Each library also opens alone. Your own films stand on Home too; a switch under Library, Add more turns that off.
- Jellyfin and Emby: sign in under Library, Add more. Jellyfin can sign in with a code instead of a password. Your place in a film goes both ways.
- Choose which folders count for your Library. Your own clips stand under My videos. Subtitle files beside a film are offered with it.
- Trakt and AniList: sign in under Settings, Accounts, with a code on your phone. What you watch there joins Continue watching.
- If PikPak still has to fetch a film, the page says so and the film starts by itself when it is ready.
- One switch for torrents from all sources, under Library, Add more.

### Improvements
- Torrents start within seconds. Up to three are tried at once and the fastest plays. The screen shows how much is here, the speed, seeders and leechers, and how many minutes are ready ahead.
- A torrent goes on where you stopped, also after the TV was off, for 48 hours.
- Films from PikPak load over several connections. If PikPak is too slow for a film, it goes on in a smaller version and says so.
- Shows start in a few seconds instead of up to a minute.
- Ready servers stand first, then the best shared torrents. The icon of a torrent shows how many people share it.
- A server that stands still is left after 8 seconds, at the same place in the film. Without internet the film waits and goes on by itself.
- Search puts the best known title first and understands "kgf", "scam 1992" and "dune 2021".
- A finished episode moves Continue watching on to the next one.
- Providers and add-ons are under Library, Add more. Removing a provider asks for a second OK.

### Fixes
- Films that come as one large file play. They stopped with "That server didn't play" before.
- Samples of ten minutes are no longer taken for the film.
- A few shows closed the app when their page opened, because a site listed an episode twice. They open now.
- Shows with extras open at season 1.
- Resume is there whether you open a film from Home or from Search.
- Security and stability improvements.

## TV 6.1.8

Released 22 December 2026

For Android TV, Google TV and Fire TV. Using TV 6.0.2 or older? It can't update itself: install the newest TV version once by hand, over the old version.

### New
- Every film and show is now looked for in everything you connected: providers, add-ons, plugins, PikPak and your own WebDAV server.
- Search asks all of them together. The best match comes first, and a small typing mistake is fine.
- Choose any episode and see its servers: rest on it and open More servers, or hold OK.
- Next episode button. At the end of an episode the next one starts after 10 seconds.
- If there is no server, Play uses a torrent.

### Improvements
- The fastest servers are on top. Play takes the best picture that runs smoothly.
- If a server fails, the next one starts at the same minute.
- Your PikPak and WebDAV folders are read by themselves.

### Fixes
- Shows opened from Home or Search find servers for every season and episode. Many found none before.
- Search with a year, like "dune 2021", and names written together, like "spiderman", find the right titles.

## TV 6.1.7

Released 21 December 2026

For Android TV, Google TV and Fire TV. Using TV 6.0.2 or older? It can't update itself: install the newest TV version once by hand, over the old version.

### Fixes
- Pressing Down while a film plays opens the controls. It used to end the film, for example right after the volume bar closed.

## TV 6.1.6

Released 20 December 2026

For Android TV, Google TV and Fire TV. A required update for older TV versions. Using TV 6.0.2 or older? It can't update itself: install 6.1.6 once by hand, over the old version.

### New
- Home is one list from all your providers, plugins and add-ons, each title once: a moving banner, Continue watching, Trending now, Live now, Because you watched, then genre rows with at least 20 titles where the catalogue has them.
- A genre line under every tab, See all with filters, and an Anime tab with its own rows.
- Live TV is right after Home. JioTV and free channels are listed together, by language and category, and you can choose several languages at once.
- Servers inside the player: press Up while a film plays to change the server, subtitles or audio. If the new server doesn't play, the film goes back to the one before.
- Free online subtitles, built in.
- Title page: choose the quality under Play, or leave it on Auto. Servers come from every provider that has the title.
- Torrents play on the TV itself, and go on where you stopped.
- PikPak has its own page in the Library, with posters and rows.
- Your own VPN or proxy works inside Droid Stream only, with one switch each.
- Allow 18+ switch on Home, off at first.
- + Providers in the top line, and Settings, About: Check for updates.

### Improvements
- The last Home shows at once when the app starts. Lists refresh once an hour, never when you press Back.
- Fast providers are asked first. Slow ones no longer hold up the rest.
- Background work stops while a film plays.
- Search shows one list with each title once.
- Larger small text, so it can be read from the sofa.

### Fixes
- Missing posters, rows cut at the edge and films listed twice.
- Play no longer stays grey while a title loads.
- Provider channels play on when their link ends.
- Security and stability improvements.

### Good to know
- On the first start the app downloads the community provider list and sets up its providers, as in 6.1.5. That takes a while. You can remove any of them in Settings.
- PikPak's new page and changing servers inside the player are new. Please tell us if something doesn't work.

## TV 6.1.5

Released 20 December 2026

For Android TV, Google TV and Fire TV. The phone and tablet version 6.1.5 is below.

### New
- Watch channels that need another country with your own VPN config or proxy: Settings, Your own VPN and proxy. Send the config from the Droid Stream phone app, pick a file, or paste it.
- Live TV: channels that only play in their home country are listed under "Needs a VPN" with their country.
- Player: fix subtitle timing by picking the line you just heard.
- The server you played last is listed first and marked "Played last", so one press of OK resumes on it.
- Live TV: a pasted M3U or Xtream link opens Add playlist, and big playlists are allowed.
- Home: region and genre filters open from one Filters button.

### Improvements
- Home keeps every row's titles on screen when you come back, and posters appear sooner with less data.
- Live TV opens at the live point instead of several minutes late, and JioTV plays with fewer pauses.
- The Home banner shows the plain title.
- Text boxes open the on-screen keyboard only when you press OK.
- TV guide: programme pictures show for more guides.

### Fixes
- Clean names in Continue watching and on title pages.
- JioTV: more channels play, including ones that said "JioTV did not return a stream", and sign-in messages are clearer.
- Remote navigation in Live TV and Settings no longer gets stuck.
- Voice search no longer closes the app on 32-bit TVs.
- A title page that cannot load offers "Search for" its name next to Retry.
- Security and stability improvements.

## 6.1.5

Released 20 December 2026

For phones and tablets.

### New
- Downloads keep every audio and subtitle track in one file, so you pick the language when you play. You can also keep only the languages you choose.
- A movie collection page: every part in release order, with watched ticks and Play next unwatched.
- Hold a poster on Home or Search for a short preview.
- AniList and MyAnimeList sync for anime, and Requests to your own Seerr server.
- Play Usenet files through your own TorBox account, and stream videos stored inside TAR, RAR and 7z files.
- Add an outside audio file to a video, in both players.
- Interface size: make the whole app smaller or bigger.
- Your own font files for subtitles, and audio delay remembered for each Bluetooth device, soundbar or speaker.
- Picture enhancement in the built-in player: sharpen, or sharpen and upscale. Off by default.
- Live TV: drag channels and groups into your own order.
- Add-ons: a nickname for each copy, its background picture, separate orders for streams, search and Home, YouTube streams and website links, and add-on lists.
- Providers: add or share a set of providers as a file when GitHub is blocked; providers their author removed are marked.
- Player: the time the video will end, optional loading details, and Skip intro and Next episode in the floating window.
- Smaller app updates that download only what changed.

### Improved
- Faster Saved list, Home "Hide watched", person pages, imports and restores, and images sized to the screen.
- Next episode keeps the same plugin and quality.
- Streams this phone may not play are marked, and Play best skips them.
- Placeholder shapes instead of loading spinners, and smoother taps, page changes and lists.
- Bigger touch areas on the title page and banners.
- Shared video links open faster.
- Clearer messages for the OpenSubtitles daily limit, a rejected OMDb key, a blocked Trakt sign-in, a site that looks blocked, and a plugin that runs out of memory.
- Live Radio tries a station's other links, marks stations that do not play here, and can go through your own VPN or proxy.
- Debrid: live AllDebrid progress, Add anyway for uncached TorBox torrents, faster Premiumize links, and the next service tried when one refuses a torrent.
- Site checks are remembered and renewed quietly.
- A broken page now shows an error page with Report instead of closing the app.
- Settings search finds the new settings.

### Fixed
- Continue watching and the Home banner show clean titles instead of names like "Tears+of+Steel" or release tags.
- Swiping a Home row back no longer opens the side menu. The menu opens from its button.
- Korean dramas show as Series on the banner.
- A backup restore keeps the server you played last.
- Played last no longer lists a stream twice or swaps its badge.
- Posters for add-on titles without an IMDb number, and real posters tried first.
- Resuming an old download gets a fresh link when the old one expired.
- Clear cache also empties Live TV lists and guides.
- Tordroid Plus is no longer shown. PikPak keeps working.
- Security and stability improvements.

## 6.1.4

Released 19 December 2026

For phones and tablets. Droid Stream TV stays on 6.0.2 until its next version.

### New
- **Your libraries as Home:** each source (WebDAV, PikPak, Jellyfin, Plex, Emby, SMB, cloud drives) opens with its own rows: Continue watching, Recently added, Movies, Shows and genres.
- **From your libraries on Home:** rows like "From WebDAV", "From PikPak" and "From Jellyfin" (switch them off in Home settings).
- **Switch accounts:** the account in use shows at the top of a library, with a pencil to switch. Your other saved accounts are kept.
- **PikPak folders:** pick a folder and view all media in it as your PikPak library.
- **Choose your library folder:** right after you add WebDAV or sign in to PikPak, the app asks which folder to use. "Not now" keeps the whole account.
- **Filter button on Home:** always in the top bar, so languages, countries, types and sources are one tap away. It left the ☰ menu.
- **Explore in your language:** an Any chip, pick two or three languages together, chips that follow your region, and More for every language.
- **Played last:** reopen a show from Continue watching and the server you played last is shown first, so one tap resumes it.
- **VLC and MX Player** can play streams that need the app's own connection.

### Improved
- **A calmer top bar:** on phones the mic lives in Search, and the notices bell sits last.
- **Player buttons** keep a visible circle next to narrow videos, and the top row never hides a button.
- **Live channels** start closer to live.
- **Sources that don't answer** get Hide next to Retry at the bottom of Home.
- **A clearer message** when an add-on or provider stream points to a device on your home network.
- **Downloads** say "All" instead of "Any" for language and quality, with a note on which downloads keep every track.

### Fixed
- Videos opened from a link no longer appear in Continue watching, where they could not be opened again. They still keep their place.
- A Continue watching title that will not open now offers "Search for" its name instead of a dead end.
- Coming back to the app no longer blanks every row on Home and loads it all again. Within a minute nothing reloads; after that Home refreshes quietly behind what you see.
- A server app running on the same phone can be added with its plain http address.
- Security and stability improvements.

## 6.1.3

Released 19 December 2026

For phones and tablets. Droid Stream TV stays on 6.0.2 until its next version.

### New
- **Live Radio music player:** the song's cover, song and artist in big letters, Share song, Find song, and the songs played before. The notification and lock screen show the song and cover too.
- **YouTube in M3U playlists:** YouTube videos and YouTube live channels in your playlists play in the app.
- **Rotate button:** turn a video between upright and sideways from the player. Portrait videos, for example from Instagram, open upright.
- **Open M3U files:** opening an M3U channel list from a file manager adds it to Live TV.
- **Internet Archive torrents:** torrent search can add Internet Archive results too.

### Improved
- **A cleaner Home:** the banner stays on the film you are touching, the bottom bar and banner buttons fit large text, Continue watching says how many minutes are left, and your own files show clean names.
- **Your phone's own font** is used for text in the app.
- **Play best starts a working server:** it waits a few seconds for direct servers before taking a slow torrent, and "download only" servers come after the ones that play.
- **Cleaner torrent downloads:** only the video, audio and subtitles land in Downloads, not the site's notes and pictures.
- **Best match** puts torrents nobody shares below shared ones.
- **Trakt:** if Trakt says the app is still in development, the sign-in window says why and offers "Use my own Trakt app".
- **Privacy page** names every service the app talks to and explains torrent sharing.

### Fixed
- A season pack could play a wrong episode when the episode you picked was not in it.
- Magnet links lost plus signs in their tracker addresses.
- A YouTube live channel that could not be read kept loading forever. It now shows an error.
- A live channel that stops with a licence error now reloads once by itself.
- Sign-in buttons stay in Library for drives you have not connected yet.
- Plugins keep their series type while a plugin update waits.
- The notice after an update shows only once.
- Security and stability improvements.

## 6.1.2

Released 17 December 2026

For phones and tablets. Droid Stream TV stays on 6.0.2 until its next version.

### New
- **See all on the Home row:** every movie of your selected sources on one page. More load as you scroll.
- **Genres from all your sources:** choose Horror, Comedy or another genre and one row shows it from your add-ons, plugins and providers together, with See all.
- **Live Radio button:** Live Radio has its own button under Live TV in the menu.
- **Cloud drives are easy to find:** the sign-in buttons for Google Drive, OneDrive and Dropbox are now at the top of Library.
- **Download torrents too:** torrent results have a Download button, on title pages and in Find streams. The finished file lands in Downloads.
- **Kids Home with real kids rows:** Family movies, Animation movies and Family shows.
- **18+ titles stay private:** they stay out of Continue watching, Trakt and Simkl. Turn on "Save 18+ titles in history" in Player settings to keep them.

### Improved
- **Fast servers first:** servers measured as Fast come first, the best quality of them on top. Then servers not checked yet, Slow ones, and those with no answer.
- **One Home row:** the row with the pencil is now "Home · From your selected sources". The second row with the same films is gone.
- **A steady Home:** the banner and the Home row keep their place while they load, so the page no longer jumps on a slow connection.
- Live TV always opens on TV channels, and Live Radio on stations.
- **Big M3U playlists:** the 40 MB limit is gone. Add playlist tells you how big a list loads well on your phone, and you can still add a bigger one.
- **M3U is easy to find:** the Live TV button is now "Add M3U / Xtream", and an M3U or Xtream link pasted on the Sources page opens Add playlist.
- **Safer kids search and Home:** titles without an age rating are judged by their genres first.

### Fixed
- Rows of add-ons that offer a genre choice show all their titles. They used to show only the first genre.
- A pasted M3U link was read as an add-on and could not be added.
- Settings search finds "Hidden titles", the list where you bring back titles you marked Not interested.
- Security and stability improvements.

### Good to know
- Some live channels need a few seconds to settle when they start.
- YouTube downloads come in up to 1080p, with the original audio.
- Kids profiles: many sources send no age rating, so the app goes by genre. Have a look at what your child can see.
- Trakt: connect it with your own free Trakt app in Settings > Personal keys & accounts.
- The TV app has its own releases. Its newest version is 6.0.2.

## 6.1.1

Released 16 December 2026

For phones and tablets. Droid Stream TV stays on 6.0.2 until its next version.

### New

- Live Radio: a Radio tab in Live TV with the stations of your country, the most played first. Tap the tab again to pick any other country. Radio keeps playing after you leave the player and with the screen off.
- Ends at: the player shows the clock time when the video finishes, also at other speeds.
- Only my languages: one switch in the Subtitles tab hides subtitles in languages you do not use.
- Counts as watched at: choose the point where a video is marked watched, from 70 to 95%.
- Any: quality and audio language in Stream preferences have an "Any" choice.

### Improved

- Live TV opens live: channels that can be rewound used to open up to several minutes late.
- JioTV plays on: channels that stopped for a moment every two to three minutes no longer do.
- A live channel that sends its video late waits once for a few seconds, in place of several short pauses.
- Less battery: Home no longer redraws all the time while a notice is unread.
- Shuffle and Random episode move on after 15 seconds without a stream, and always tell you how the search ended.
- Kids profiles: switching profile closes the open video, also in the floating window, and its progress stays with the profile that opened it.
- Personal keys: paste a sign-in link from your email, zoom with two fingers, or open the Desktop site.
- The in-app browser's close button is always there, and "Files and cloud drives" is always on the Library page.
- An add-on or plugin that is gone for good now says so.

### Fixed

- Live links that start with rtmp:// play, also the second time. A link that cannot play says why.
- Radio stations that ended in a format error now play.
- The speed badge no longer calls a fast server "Slow" while it plays.
- A split archive with a missing part names the part that is missing.
- Security and stability improvements.

## 6.1.0

Released 15 December 2026

For phones and tablets. Droid Stream TV stays on 6.0.2 until TV 6.1.

### New

- Live TV, India: with India as your country, the India tab also shows the channels of your signed-in JioTV account. A channel found in several sources becomes one row with one TV guide and plays whichever source starts fastest, moving to the next if it fails.
- Live TV tabs: Favourites, Recent, your country and All playlists; pick the country from its tab and edit tabs with the pencil.
- Your own VPN and proxy: add a WireGuard config or a proxy and choose which parts of the app use it. Geo-blocked channels show under "Needs a VPN" with their country instead of being hidden. "Send to TV" can pass the config to a paired Droid Stream TV after you confirm.
- Live TV: lists update in the background on Wi-Fi and mobile data; "Currently dead" lists channels that are not working, with the reason and Retry; free TV guides cover many more countries (Open-EPG, EPGSHARE01 and DStv added); lists made from your own videos get their own guide.
- Cloud drives: OneDrive and Dropbox join Google Drive. Simkl and AniList sign-in work with the app's own keys. Trakt sign-in with the built-in button is waiting for Trakt to approve the app. Until then, "Use your own Trakt app" in Settings > Personal keys & accounts works.
- Voice search in English and Hindi works offline in every search box after a one-time speech pack download.
- Subtitles: sync them by picking the line you just heard.
- Downloads: see, copy and share each download's link; share a torrent's magnet or .torrent file.
- Player: when a video cannot play, it says why with a short error code, "Copy details" and "Send report". While buffering it shows the server's speed, and "Try a lower quality" appears when playback keeps stalling.
- Browser: pressing Home while a web video plays opens it in picture-in-picture.
- Casting: Chromecast and Google TV devices appear in Android's media output switcher (Android 13+).
- Plex: download a smaller copy made by your Plex server, and use a Plex Home user per profile.
- Torrents: seeding is on by default (you can turn it off); a torrent's own subtitle files are listed.
- Terms of Use: Copyright notices (DMCA) and Age (13 or older) sections; you are asked to accept the Terms once more.

### Improved

- A much smaller download, with no feature removed.
- Home: sources that are not working move below the working ones; the phone header has the mic, Browser and Downloads; posters without a score get their IMDb score; the region tab starts on your own country.
- Text follows Android's Bold text setting; Easy view covers the player too.
- Player: live streams retry before moving to another server; a stream without sound says so; faster seek previews; skip intro works on later anime seasons.
- JioTV: new pack channels show up within minutes, staying signed in is more reliable, and expired links are refreshed while you watch.
- Torrents and downloads: YouTube downloads resume after a dropped connection; .torrent files and magnets from other apps show the usual choices with Watch online first; torrents show their real names.
- Settings search finds many more settings and opens them scrolled into view.

### Fixed

- The Cast button and opening a WebDAV server no longer close the app.
- Restoring a setup backup keeps your installed providers.
- Files, WebDAV playback and resume work again on home networks.
- JioTV sign-in no longer rejects a right SMS code, and more JioTV channels play.
- Live TV: swipe to change channel keeps working; lists opened offline load once the connection is back; channels no longer show another channel's guide.
- Many smaller fixes across downloads, torrents, the player, the browser and settings.
- Security fixes and improvements.

## 6.0.2

Released 9 December 2026

- Coming from 5.x: 6.0.2 starts fresh; old 5.x data is not carried over.
- Connected TVs: pair Droid Stream on your TV by scanning its code, find TVs on your Wi-Fi, and send a title or a stream to the TV with your place in it. A TV remote on the phone: arrows, OK, Back, Play or pause, search and links on the TV, and TV sign-in to PikPak or JioTV.
- Voice search and player voice commands work on phones without Google (LineageOS, Huawei and other de-Googled phones) through Android's on-device recognizer or an installed speech app.
- Live TV: an Xtream account has "Movies and series" with posters and episodes; programme reminders come on time.
- Player: when a video will not start or keeps stalling, the player moves one quality lower on the title's other servers and says so; a server you picked yourself is never switched. Videos the built-in player cannot show move to VLC at once with "Trying another player…" and "Try the original again". The screen stays on while a video plays or buffers.
- Player: a subtitle you picked for a title is chosen again on the next play, also a downloaded one or one with no language tag.
- Torrents: "Play what is downloaded" streams an unfinished torrent; finished torrents no longer sit on "Finalizing"; the Torrents card counts your torrents.
- Downloads: new links, magnets and import lists always show in the list; a magnet ending in a half-typed "%" no longer closes the app.
- Browser: DuckDuckGo (default) or Google as search engine; "Skip tracking redirects" and "Hide cookie banners" work for many more sites.
- Library and Home: watched titles leave History; Jellyfin, Emby and Plex collections as a Home row; each movie edition keeps its own place.
- Recoveries: clearer reports and "Also delete the repaired file?" when removing a row.
- QR scanning works on tablets with only a front camera. OneDrive, Dropbox and Box show as "Coming soon".
- Security fixes and improvements.

## 6.0.1

Released 8 December 2026

- Unencrypted (plain http) streams from public servers play through the app's WARP tunnel; if WARP cannot connect, the player asks before playing them anyway. Streams from your home network and https streams are unchanged.
- When a site seems blocked by your internet provider, the player says so once and offers "Turn on WARP".
- Player: a video that shows no picture for 15 seconds no longer sits on the spinner; the rescue steps run and the player says when nothing worked.
- File rescue: "Use a working video from the same camera" rebuilds an MP4 whose end was cut off into a playable copy.
- Torrents: Delete asks first, with "Remove from list, keep files" when the files are already in your folder.
- Security fixes and improvements.

## 6.0.0

Released 7 December 2026

- Merge all: Home shows rows from every installed source (add-ons, providers, Top 10, torrent sites and your own servers), on by default, and a failing source loses only its own rows.
- Home: Filter with your languages first, Top 10 and source chips; "Because you watched" and "Continue on Trakt" rows.
- Title pages: a download button on every episode and movie.
- Player: the fastest server plays first, with speed badges, and moves to another server when one keeps buffering; torrents play in the app's player; a control layout editor, a Subtitle style page with live preview, HDR badge, Match frame rate, audio delay, skip times from AniSkip, IntroDB and your own servers, and shuffle.
- Links from other apps (magnets, torrent files, videos and files) open a confirm card first.
- Downloads: the fastest mirror for season downloads, Keep next ready with the app closed, a notification per download, watch while downloading, and your Droid Stream 5 downloads found after the update.
- Search: sources switched off in the Filter are not searched; Excluded qualities are hidden; "Retry failed" asks only the providers that failed.
- Live TV: an info bar and channel list over the video, backup streams ranked by health and speed, now and next for every list, Manage channels with your own groups and favourites, guide offsets, programme search, a guide report and a playlist editor.
- Torrents and debrid: fifteen built-in torrent sites and downloads from debrid services.
- Browser: userscripts.
- Settings: region and content languages, audio and subtitle languages per profile, Clear cache automatically, accent and wallpaper colours, haptic feedback, and a crash log.
- Updates: "What's new in <version>" in Settings > About > App updates.
- Backups: add-ons, providers, bookmarks, Live TV, server sign-ins and debrid keys travel in backups; backup sync can use a WebDAV source.
- Security fixes and improvements.

## 5.9.12

Released 16 November 2026

- Videos start faster: the player opens the first good server at once, says which server it is trying, and moves on by itself when one does not start.
- Resume opens the video where you stopped.
- A new subtitle menu: an On/Off switch, simple timing, working subtitles first, and OpenSubtitles versions listed by release name with "Matches this file". Each version keeps its own timing.
- A subtitle that does not load is marked "Couldn't load"; the player switches to another one in the same language or offers to search OpenSubtitles.
- The subtitle search covers 21 more languages, among them Tamil, Telugu, Malayalam, Bengali and Urdu.
- Server errors (for example 502) are explained in plain words, with Try again and other sources.
- Voice search listens inside the app; search results say which sources did not answer, with Try again.

## 5.9.11

Released 14 November 2026

- Merge all, on by default: Home shows rows from all your providers, add-ons, Top 10, Because you watched, MDBList and your libraries at once. A title on several sources shows once with a +N badge and "Also on".
- Rows load in the background, and a slow source never holds up the others.
- Updates: the update screen offers Update and Exit, never covers a playing video, explains when a device cannot install, and says how much space it needs.
- Server speed: speed badges, a Top pick and Check speeds; the player starts on the fastest server and moves to the next one when a video keeps buffering. Downloads pick the fastest server and adjust their parts to the speed.
- Storage: Clear cache automatically, on by default, never removes progress, downloads, sign-ins or settings. Partial downloads survive Android's Clear cache.
- Fixes: VLC seeking, skip buttons and chapters work in seconds again.
- Security fixes and improvements.

## 5.9.10

Released 13 November 2026

- Update downloads keep going in the background with a progress notification, pick up after a connection drop, and the install prompt opens when you come back.

## 5.9.9

Released 13 November 2026

- The app in about 55 languages, including Hindi and other Indian languages, with right-to-left layout for Arabic, Urdu, Persian and Hebrew.
- Getting started installs nothing by itself: choose add-ons, plugins or community providers. A region per profile.
- Home: add-on catalogs as rows, Settings > Home rows, a Home Filter and tabs, "Available on", "New episode" badges, IMDb scores on posters and a Calendar.
- Titles and search: all sources of a title in one list with quality badges, one search over providers, add-ons, torrents and your libraries, voice search, trailers, MDBList, Random episode and Shuffle.
- Player: your audio language everywhere, subtitles from subtitle add-ons, a dimmer subtitle style for HDR, better anime skip times.
- Live TV: free lists and guides update in the background, offline channels hidden, backup streams, Xtream Codes login and scheduled recordings.
- Torrents: file priority, trackers and sequential download, IP blocklist, proxy with sign-in, seeding limits, RSS rules and creating torrents.
- Downloads: download any direct source, downloads that continue after the app was closed, Download controls (speed limit, Wi-Fi or charging only, daily window) and plain-language reasons for failures.
- Video downloader: channel and playlist subscriptions, file name templates and cutting by chapter.
- Cloud sync with a code or QR code, Watch party, and Add from phone or PC for TVs.
- TV: layout fixes, bigger text, a screensaver and Lite mode for low-memory devices.
- Updates: choose where to download an update; a smaller APK for 32-bit Android.
- Fixes: a crashed screen offers Go back, Try again and Report; requests time out instead of hanging; restarting the phone no longer crashes downloads.
- Security fixes and improvements.

## 5.8.1

Released 10 November 2026

- New-episode alerts and "Keep next episodes ready" refresh in the background and wait while the battery is low.
- This update is required for 5.8.0.
- Security fixes and improvements.

## 5.8.0

Released 8 November 2026

- Updates: when a new release is out, an Update required screen offers Update and Exit; it waits until you leave the player, and downloads, torrents and recordings pause safely before the install.
- Live TV no longer freezes while the TV guide loads.
- Browser: sites ask before using the camera or microphone, "Ask before opening other apps" really asks, and sign-ins are no longer wiped at every start.
- New: App lock in Settings > Preferences > Privacy and security.
- Torrent and SMB playback use a new built-in streaming server.
- Library updates: VLC 3.7.7, Media3 1.11.1, a new notification library and other components.
- Every release lists the SHA-256 of each APK in a SHA256SUMS file.
- Security fixes and improvements.

## 5.7.1

Released 7 November 2026

- Torrent engine update.
- Home: the browser and search icons are the same size.
- Live TV: the World chip shows its country's flag and name.

## 5.7.0

Released 7 November 2026

- Live TV: World channels get a TV guide by themselves, All countries in Change country, and Multi-view with 2 to 4 channels at once.
- Audio: Night mode and Dialogue boost in the player's audio menu.
- Downloads: Download season and Keep next ready for shows, with series downloads listed in Downloads.
- Calendar and new-episode alerts.
- Plex sign-in with a code, Jellyfin Quick Connect, and progress synced back to your Jellyfin, Emby and Plex servers.
- Title pages show IMDb, Rotten Tomatoes and Metacritic scores.
- Backup sync to a WebDAV folder; backups carry Live TV playlists and favourites; Send setup to another device.
- Player: chapters with skip for intros and credits, finer subtitle delay, sync tools, a second subtitle, subtitle translation with your own service, Match frame rate, and Dolby Vision profile 7.
- Android TV: Continue watching in Play Next, a pause screen and a screensaver.
- DTS and TrueHD play again in the built-in player.

## 5.6.1

Released 7 November 2026

- Watch online for any magnet or torrent.
- PikPak and debrid services in the poster library, with PikPak quality choice.
- Tordroid Plus as a Library source.
- Remote control from AriaNg and command access for downloads (both off by default).
- Continue on Trakt, Simkl scrobbling, and skip times from Emby and Plex.
- Live TV: a guide for Favourites and Recent, and free World channels for any country.
- Send a problem report from About and the error screen.
- A smaller arm64 APK next to the universal one.

## 5.6.0

Released 7 November 2026

- Skip intro, recap, credits and previews for every show.
- Play best moves to the next source by itself when one fails.
- Trakt and Simkl sign-in with a code and QR code.
- Live TV: guide grid, catch-up, reminders, pause and recordings of channels without DRM.
- Profiles with their own history and library, a kids mode and PINs.
- A video and audio downloader for links shared from any app; MPEG-DASH and FTP downloads.
- Smart unblock, on by default, for sites your provider blocks.
- A built-in browser.
- Save photos from social apps.
- Your version and build number with Check for updates in Settings.

## 5.5.0

Released 7 November 2026

- Live TV in the Home provider menu, free Indian channels from the iptv-org list, and Jio sign-in.
- Sign-ins stay saved as long as each service allows.
- A poster library for WebDAV, Plex, Jellyfin and Emby.
- Picture-in-picture and background audio.
- Search puts the closest title first; watched badges and "Hide watched".
- Torrents open in external players such as VLC and MX Player.
- The 32-bit ARM torrent engine works.
- Security fixes and improvements.

## 5.4.0

Released 6 November 2026

- Platform update to newer app libraries.
- The Restart button on the error screen restarts the app; Erase all local data and Restore backup restart properly.
- SMB sources keep working; a smaller app with unused files removed.

## 5.3.4

Released 6 November 2026

- A Torrents tab with multi-site search.
- Debrid and cloud services: TorBox, Real-Debrid, AllDebrid, Premiumize and more.
- SMB, WebDAV, Jellyfin, Emby and Plex sources, and a VLC player option.
- A multi-connection downloader with a queue and HLS downloads.
- In-app updates from GitHub Releases.

## 5.3.3

Released 6 November 2026

- Cloud files in Library and PikPak file listing.
- Fixed wrong title matches and the Search tab.
- Shared links open while the app is running.
