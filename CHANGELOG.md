# Changelog

## 10.2.5

Happy New Year from the MegaNexus team — and RemotePlay is now free for everyone.

- **RemotePlay is free**: no trial, no licence, no sign-in. Open RemotePlay on the TV, scan the QR code and the phone is your remote, with every app and Watch here. A device whose trial had ended works again; a phone paired before stays paired.
- RemotePlay asks no licence server any more: the licence code, its account pages and its engine files are gone from MegaNexus. It also works on systems the licence engine had no build for.
- RemotePlay opens its port on the network only after it was opened on this TV once.
- The New Year's greeting on the TV, once (HUB or MegaNexus Home, until the end of January).
- Everyone who supported RemotePlay with a Lifetime licence: thank you.

## 10.2.3

- Rewind collections on the phone: their tiles, their artwork at the top of the page and their logo now show in RemotePlay too (the pictures drawn on the box were left out).
- Rewind collections on Home always wear the look you chose: after the pictures are drawn, every collection takes that look's own tile, artwork and logo (collections added earlier kept an older drawing).

## 10.2.2

MegaNexus Rewind — your year in films and shows, on the phone and on the TV, with its own collections on Home and the music of your year. Subtitle timing you can see, and RemotePlay that belongs to a profile.

**MegaNexus Rewind**
- Your year as a story, made from every tracking service you use (Trakt, Simkl, Nuvio, MDBList, WeTrakr, AniList, MyAnimeList and MegaNexus itself): hours watched, your busiest month and day, your top show and binge, your longest streak and biggest day, your longest film, your genres and decade, your actor and director of the year, your top five shows and films, your first and last title — and who you are as a viewer, one name from many, with its own icon.
- On the phone (RemotePlay › Apps › Rewind): the full story; "Take it with you" makes share cards in four styles and a video of your year; once you have seen it, sharing and Home are right under Play. A note in the top pill says when your Rewind is here.
- On the TV (HUB › Apps › Rewind): the story to watch, Left / Right to move, OK to hold. Once a year the HUB or MegaNexus Home tells you it is here — not if you already opened it.
- Music: your year's own themes — your top show's opening, your longest film's score, your actor's film… — found on YouTube as the story reaches them and ready before their slide. On the TV only the sound is played (no loading circle); the phone has a sound button, the TV's Menu key turns it off. Without YouTube's add-on Rewind simply plays without music.

**Rewind collections on Home**
- Every Rewind list is a collection of its own under Continue Watching — Starring your actor, Directed by your director, your genre's films and shows of the year, the best of your decade, the year's top movies, box office giants, breakout shows, hidden gems and more — each full of titles, and any of them can become a row. First comes Rewind <year>, the whole year with every row inside.
- Each one is drawn on your box from your own year: a landscape tile, its own artwork above the rows and its name as a logo. Choose the look on the phone — Big year, Cinema, Editorial, Scope, Glow, Collage or Mosaic. Everything is in English.

**Subtitles**
- Subtitle timing with the lines in view, on the TV and on the phone: move them earlier or later in 0.1 s steps, or pick the line that is being spoken now — the subtitle is written again with every line in its new place.

**RemotePlay**
- A phone belongs to a profile: paired once, it chooses whose it is (with the profile's PIN). It works for its own profile only, and its Rewind is always its own.

## 10.2.1

Studio on the phone — your film's Dolby Vision and HDR, exactly as the source sends it. Phones stay paired through updates, and a broken settings file repairs itself.

**Studio (new app on the phone)**
- Apps › Studio shows the picture that plays now: Dolby Vision profile, level, FEL / MEL, CM v2.9 / v4.0, the video and the screen.
- Scene brightness (L1) as a live graph — darkest, average and brightest light of each shot, on the PQ scale with nits.
- Source and mastering: the mastering display with its colour triangle against BT.2020, P3 and BT.709 (Profile 5: the source primaries of L9), MaxCLL / MaxFALL, L4, L5 active area, L6, L9, L11.
- Trims: every L2 and L8 target display (in nits), L3 offsets — each value with its change from neutral.
- Reshaping curves: the RPU's mapping of luma and both chroma channels, computed as libplacebo computes it; the FEL's NLQ values. Every value is read from the stream's own metadata and checked against FFmpeg.
- CoreELEC: what goes to the TV (Dolby Vision, HDR10, SDR or bypass, the HDMI mode, EOTF and colourimetry), whether the box changed the metadata, single- or two-track dual layer, HDR10+.
- Raspberry Pi 5 with PiDV-FEL (1.0.1 and later): the engine's GPU time per picture and its reconstruction, and the Dolby Vision settings changed live — enhancement layer, upscale, chroma MMR, filters, infoframe, CM v4.0 metadata, L2 trims — for this video or for every video.
- Where it works: PiDV-FEL, CoreELEC 22, CoreELEC avdvplus and the x86 Dolby Vision LibreELEC builds give everything; CoreELEC cpm / P3i give L1, L5, L6 and the source range; other boxes show the HDR type and the video. Studio is part of RemotePlay (the phone), not of the TV.

**LibreELEC: Flatpak apps on the HUB** (came with 10.2.0, listed here at last)
- On LibreELEC and its builds (also PiDV-FEL), a long OK on the HUB's apps row offers **Add an app (Flatpak)**: the Flatpak apps of LibreELEC's repository — a web browser, YouTube for TVs and others. Kodi installs the one you pick.
- Every Flatpak app installed gets its own HUB tile, made like MegaNexus' own: two colours taken from its icon, its logo in the middle, lit when focused. It goes to the end of the apps row and moves like the others.

**RemotePlay**
- A paired phone stays paired when Kodi restarts or MegaNexus updates. While RemotePlay's licence check was starting or stopping, a phone that asked just then was told it was not paired and forgot its pairing — now it waits a moment and carries on. Paired again anyway, it takes its old place in the list.

**Fixes**
- A settings file Kodi could no longer read — cut off when Kodi was stopped or the power went while it was saving — left every choice at its default and refused to save any change (GitHub #60: AIOMetadata rows stuck as cards, "Show as" could not be changed). MegaNexus now keeps a copy of the last good settings and repairs the file at start, with everything the damaged file still holds.
- Dolby Vision diagnostics on the Raspberry Pi 5 show the real profile and FEL / MEL instead of "unknown", and what PiDV-FEL's engine does.

## 10.2.0

Music like a real music player, Favourite songs and playlists, server mode, auto off — and YouTube, Watch here and big screens on the phone. And smooth playback with the player menu open on every box.

**Smoother playback with the player menu**
- A Home you left for a film no longer costs anything while the film plays. Kodi kept working through all of Home's rows with every picture, even though Home was closed — now its rows rest until you come back.
- The opening screen is let go once Home is up (it stayed in memory, and in Kodi's work, for the whole visit).
- The round player buttons no longer scroll their hidden names when focused — that redrew the screen on every picture.
- Raspberry Pi 5 with Dolby Vision: the player's shade is plain black, so no bands show through it.

**Music**
- Now playing on the phone: the song's cover big over its own colours, the controls under its name, and the whole list of what plays next. The picture changes with the song; Back leaves the small bar at the foot as before.
- Up next: swipe a song right to like it, left to take it out of the queue — a strip under it says which. The queue fills itself: with 15 songs left it adds songs like the one playing, from your artists and from your Favourite songs, up to about 50.
- Favourite songs and playlists of your own, the same on the TV and the phone: the heart on Now playing and on the small player (on the TV too), a long press on any song (the menu key on the TV) — add to Favourite songs, add to a playlist or a new one, take a song out, rename or remove a playlist. Liked songs wear a heart on their poster, as watched films wear a tick.
- On the TV, Now playing has a queue button: what plays next in MegaNexus' own page — Play now, Move up, Move down, Remove, the heart. Music's menus are MegaNexus' own, in the theme's colours.
- The song's quality on Now playing — on the TV as Kodi plays it (e.g. FLAC · 24-bit / 96 kHz · Lossless · 2304 kbps), on the phone too.
- Your own songs (your folders, Kodi's music library) play on the phone, sent by MegaNexus as they are — a FLAC stays FLAC; WMA, APE, AIFF and DSD are made FLAC on the way. Songs from your sources and cloud already reach the phone as the original file.
- Songs follow one another at once: the next song's address is asked 30 seconds ahead. No fades any more — on the phone or the TV, MegaNexus never changes the volume.
- The heart is in every icon pack (Classic, Apple TV, Neon, Retro, Duo). No white dot on the song's bar (its fill shows where the song is; it still seeks).
- Artists and Playlists screens on the phone show their pictures in the hero; Playlists lists yours first.

**Server mode and auto off**
- Server mode: when a phone connects, a card in the corner offers to turn the TV off (over CEC) — or, on a computer, the screen black — while MegaNexus keeps serving the phone. Wake TV from the phone, any key, or the power menu brings it back. One offer per session; a phone that said No is not asked again for 12 hours, and nothing is offered while anything plays.
- Settings › RemotePlay › Server mode: Auto (the TV off on CoreELEC / LibreELEC / Raspberry Pi and other devices where Kodi drives the TV over CEC, the screen black elsewhere), TV off over CEC, or Black screen.
- HUB Settings › Power & auto off: after 30 minutes to 3 hours with nothing playing, no key and no phone, MegaNexus suspends, shuts down, closes Kodi — or only turns the screen off. A card counts the last minute down; any key keeps it on.

**RemotePlay**
- After the 14-day trial the phone shows a page with the Ko-fi Lifetime link and opens again by itself once Lifetime is given (no refresh needed); the last three days show a note once a day.
- The screen after a film shows only on the device whose player stopped: on the phone its own (next episode tile or similar posters, Send review, Resume, Rewatch, Exit), on the TV a row with Resume.
- Watch here: a faster first source and a quick move to the next one, pieces cut at the film's keyframes, the place kept after changing the sound, wrong (too long) files passed over, resume across IMDb / TMDB ids.

**RemotePlay — the phone**
- YouTube starts in about two seconds on iPhone, Android and Chrome on a PC: MegaNexus passes YouTube's own stream on as it is (no re-making it), and the full player plays its sound.
- YouTube plays the video's original sound, not one of YouTube's AI dubs. Settings › YouTube › Sound picks a dubbed language instead when a video has one — on the TV and on the phone.
- Watch here opens under a hero — the picture and logo of the page you came from — with the video in the middle, never bigger than the screen allows. The subtitle and sound pills are the size of the other buttons.
- Big screens (a PC, a tablet lying down): pills, matches, tables, episodes and sources sit in the middle; the Apps are full size, three across.
- Search grows out of the magnifier over the whole screen; its results open on their own screen with a hero.
- Pages with no picture of their own — channels you follow, a channel, IPTV groups, artists, playlists, a server's views — take their cards' pictures.
- Watch here: a tap while the film is still being prepared now takes that preparation instead of starting a second one next to it. A film's link is prepared only once its page has stayed open three seconds, one film at a time — paging through titles asks your debrid service nothing.
- The plan in the top pill no longer shows its two words over each other; a focus ring follows the pill's shape.
- Chrome on Android: chrome://flags alone does not give a full-screen app (Chrome builds installed apps only for HTTPS addresses) — a proper fix is planned.

**On the TV**
- MegaSport: a club's news can be reached with the remote (Overview: down from the tabs, right from the form).
- Settings › YouTube › Sound: the original or a dubbed language for Kodi's YouTube add-on.
- The player says Dolby Vision when your box turns HDR10 or SDR into Dolby Vision (CB1, LibreELEC Hades, CoreELEC VS10).
- The screen after a film stays until Exit or Back, also when the phone started the film.

## 10.1.1

Fixes for the phone after 10.1.0.

- The top pill finds your TV's name and its days or Premium again when the page was opened before the TV (it kept "Device").
- The opening animations reach under Safari's bottom bar — the posters no longer show through below them.
- A club's and a match's hero behaves like a title's: pull it down and its arena grows; scroll and it stays behind.
- MegaSport's hero shows the sport on now (your add-ons' events, live first, or today's matches) on a phone that has not opened anything yet — e.g. RemotePlay added to the Home Screen.
- A film's or a series' page opens on its logo — no more flash of its name first.
- Pictures come much quicker: TMDB's full-size pictures (1.5 MB and more) now reach the phone in its size (about 120 KB).
- Everything opens at once again: the top pill's turning light kept the phone busy all the time (about a tenth of its power) and slowed posters, heroes and collections — it now turns on the graphics chip.
- A film's or series' hero shows one picture, never one and then another.
- Browse all of collections opens on their pictures, each with its logo.
- Chrome on Android: RemotePlay has an app manifest and icons. Chrome installs apps only from HTTPS addresses — on your home network (http://…) turn on chrome://flags › "Insecure origins treated as secure" for the TV's address, or use Add to Home screen › Create shortcut.

## 10.1.0

The phone gets MegaNexus' big heroes everywhere, MegaSport gets real arenas, and a round of fixes on the TV.

**RemotePlay — the phone**
- A simple entrance with our logo; each app grows out of its HUB tile and its logo flies up into the top pill.
- Every screen, pill and button in your theme's two colours — all six themes, the watched ticks and the poster pills too. Pills glow softly, with no hard edge anywhere.
- Every page opens on a big hero like MegaNexus' own: Library (each service in its colour and logo, its newest pictures), Calendar (the day and month, swiped day by day), collections with their own logo and pictures, see-all pages, IPTV films, series and channels (a channel with no picture gets one made of its logo).
- IPTV films and series show their big picture at once; IPTV groups show their channels' logos; a broken channel logo shows its name.
- MegaSport: clubs and matches open on their sport's arena (from the stand on a phone lying down, from above on an upright one), then the club's news picture. Line-ups on new pitches, courts, rinks, cages and rings; tap the field for full screen and pinch to zoom — the names keep their size, so they never cover each other. Each side in its kit colour.
- Landscape: the top pill as wide as the rest, the big pictures' logos and words in the middle, the Remote opens again.
- RemotePlay works on Android (Kodi 21).

**On the TV**
- A TV's own remote (HDMI-CEC) opens the HUB's apps with OK; Menu or Options moves and hides them.
- MegaIPTV's guide fills the hours your list's own guide leaves empty, and Kodi takes the new guide at once.
- Season numbers and the episode ratings screen take the theme's colours; the season circle shows only on focus.
- MegaSport's pages stand in their sport's arena; the line-ups use the new surfaces.

## 10.0.0

RemotePlay on your phone, badges on every title, six themes and a deeper MegaSport.

**RemotePlay — MegaNexus on your phone**
- Scan the QR code on the TV and your phone is the remote: the keys, typing and the volume.
- Browse MegaNexus, MegaIPTV, MegaSport, YouTube, Music, Plex, Jellyfin, Emby and Local Media on the phone and play on the TV — or tap *Watch here* and it plays on the phone itself, every format, straight from your debrid service.
- It has its own licence: sign in once with an email code or your phone's QR code, 14 days free, then Lifetime on Ko-fi. That is what keeps MegaNexus going; everything on the TV stays free.

**The look**
- Six themes, each a whole look: Royal Neon (every device starts with it), Nexus Blue, Midnight OLED, Ember, Aurora and Crimson Velvet. Icon packs (Classic, Apple TV, Retro, Neon) in the theme's two colours.
- Badges on every title: what it is, its genres in their own colours, Ongoing / Tomorrow, the episode's, season's and series' dates and the time left. Three styles: Text only (the default), Pills or Soft.
- Trending now on TMDB on MegaNexus' top row. The HUB shows trending or a picture of your own; the screensaver keeps its own pictures.
- Smooth animations, on for everyone: a title's page grows out of its card and back into it; Top 10 cards grow in place.
- A loading screen for every app, the Calendar's days as date tiles, bigger posters and a search in sections in Music.

**MegaSport**
- The Match Centre: stats, line-ups on the pitch with the players' faces, events, the table and head-to-head; team pages and news.
- Alerts for the teams you follow: kick-off, every goal and the final score (except while you watch, everywhere or off).
- MultiView from the player too; its list of live streams shows at once. The Tables never wait without a cursor.

**And**
- Local Media is an app of its own on the HUB: your Kodi library with Continue Watching and Next Up, collections, folders and the films and series in folders Kodi has not scanned yet (#46).
- After a film the TV switches its refresh rate back once — no second black, no HUB in a corner (Amlogic, Fire TV Cube).
- Lighter on TV boxes: in Lite mode no trailer plays inside the cards.
- The user guide (HUB Settings > Help & diagnostics) tells all of it.

## 9.2.0

A new look, MegaIPTV and MegaSport as apps, and MultiView.

**The new look**
- Bigger cards everywhere, the title's picture across the whole top and its trailer behind the page.
- The HUB: every app a tile - MegaNexus, MegaIPTV, MegaSport, YouTube, Music, Plex, Jellyfin, Emby and the games (Retro, Guess it!, Poker); HUB Settings, Kodi Settings and Power are round buttons.
- Every screen's top bar is round icons with the name of the one under the cursor; the player's buttons are one round row.
- Three sets of letters (Themes > Letters): Barlow, Poppins and Fira Sans, with an outline over pictures. Every description shows whole lines - nothing cut at its foot - and on Home it reaches down to the next row's name, on a title's page down to its buttons.
- A title or description in a script these letters do not have (Korean, Chinese, Japanese...) comes in English from TMDB instead of boxes.
- Studios' logos lead the release row; a card's banner (New tomorrow, Next episode) is as tall as the watched mark.

**MegaIPTV**
- Your IPTV lists as Home-style rows: Live TV (Last played first, then your groups), Movies and Series.
- In the player: Channels as small tiles over the picture, Previous / Next, Last channels, Catch-up and From start from the server's archive.
- Options: which rows show and in what order.

**MegaSport**
- Live scores of every sport (live, today, coming up), league tables and your favourite teams and leagues - their next matches and results.
- Each match shows the streams of your sport add-ons and the IPTV channel that shows it; Remind me on a match that has not started.

**MultiView**
- Two to four channels and streams in one picture (the player's MultiView button, or MegaSport's MultiView): the cursor's tile is the one you hear, OK plays it alone, Add channel, Layout, Take out and Close under the tiles.
- At most one IPTV channel (an IPTV provider serves one connection); the others are live streams of your sport add-ons.
- Needs ffmpeg - on CoreELEC / LibreELEC the "ffmpeg tools" add-on of their repository (MegaNexus offers it).

**And**
- Subtitles in MegaNexus' letters and four sizes (Settings > Playback & subtitles > Subtitles).
- After "Who's watching?", an option to go straight to MegaNexus instead of the HUB (Settings > Profiles).
- Nuvio signs in with its QR code only (Nuvio refuses e-mail and password sign-ins from TVs).
- A series is marked watched only once every aired episode is; a service's newer watch wins over an older mark set by hand.
- Music add-ons can be added from the phone page's Add-ons tab too.
- The backup also holds the subtitles' font and size, the Library's sections and place, the Games app's folders, the watched marks set by hand, MegaSport's reminders and the Plex and WeTrakr sign-ins.
- The user guide (HUB Settings > Help & diagnostics, and the phone's Help tab) tells all of this.

## 9.1.7

Sign in to Nuvio with a QR code.

**Nuvio account**
- Nuvio now refuses email-and-password sign-ins from MegaNexus ("Too many requests"), even on the first try, while devices already signed in keep working (#50, #53, #55). Sign in now works the way the Nuvio TV app does: MegaNexus shows a QR code and a short code; open nuvio.tv/link on your phone, sign in there and confirm. No password goes through the box.
- Settings > Accounts > Nuvio account: Sign in · QR code, Sign in with email and password, Sign in with email on your phone. The first start's Connect Nuvio account uses the QR code.
- A failed sign-in says why (too many tries, wrong details, not reachable, Nuvio not answering) and writes the reason to the log, never the email or password.

## 9.1.6

Plex, Jellyfin and Emby show their rows again.

**Plex, Jellyfin and Emby**
- Their apps opened with every row empty since 9.1.4: the rows were made, but never asked the server for their titles. They load again as you move to them (#49).
- A library row goes on loading as you scroll near its end, instead of stopping after the first 40 titles.
- A row whose server did not answer says so, and selecting it asks again.

## 9.1.5

The source list keeps the big files first again.

**Sources**
- Choose stream and Autoplay put large files under small ones for up to an hour: with "No limit" for the size, every file above 80% of the measured network speed went down, and one measurement taken while Home was loading read 7.7 Mbit/s on a 77 Mbit/s line (a 5.5 GB limit for a film).
- "No limit: fit the network speed" is now off for everyone, and new installations start with it off. Switch it on again in Settings > Playback > Automatic stream choice if you want it.
- Switched on, it uses the better of the last two measurements, and a measurement under half the one before is taken again after 5 minutes - a busy line no longer counts as a slow one.

## 9.1.4

A screen after every film and episode, Plex, Jellyfin and Emby as apps of their own, collections that open at once after a film - and Kodi no longer growing while a film plays.

**After the film**
- A screen of its own when you leave a film or an episode: its picture, how far you got ("You stopped at 23 min · 54% left · 27 min to go", or "You finished the episode") and a bar that fills with it.
- The places your watch was saved to come in one by one - MegaNexus, Nuvio, Trakt, Simkl, MDBList, WeTrakr - each only once it has said it took it.
- Rate it at once with 1 to 10 stars (Trakt and TMDB, the ones you are signed in to), or Write a review on your phone through its code.
- A series offers its next episode in the corner, a film four titles like it. Exit (where the cursor waits) and Back go back where you started it - drawn behind the screen meanwhile, so nothing flashes and nothing is slow.
- The weather, the clock and your profile stay at the top.

**Faster**
- Collections opened right after a film: 0.15-0.35 s on a Fire TV Cube instead of 3.5 s - they are read into memory while the screen after the film is up.
- A collection opens from memory the first time too; the tiles around the cursor are read ahead, and that waits while a collection opens.
- Leaving Settings rebuilds Home only when one of your settings changed.
- Home and the collections no longer redraw a whole row card by card when Continue Watching changes after a film.

**Plex, Jellyfin and Emby**
- Each server is an app of the HUB with MegaNexus' Home: the server's own rows (Plex's home hubs; Continue Watching, Next Up and each library's Latest), every library, Libraries, Options and the server's settings.
- Local media: films and series in one row, each folder a row of its own or a tile under its own name. All local movies / series opens on MegaNexus' own page, as Browse all (GitHub #46).

**Continue Watching**
- A show whose episode Trakt, Simkl or MDBList has as watched gets its next episode - WandaVision had no card at all after an episode left at 88% (those services count it from 80%). The share that counts as watched is your setting everywhere.
- An episode or film left in its end credits counts as watched, when TheIntroDB, SkipDB or your media server know where the credits begin.
- While a film plays its progress goes to Nuvio once a minute; stopped or ended, at once as before.

**Playback**
- A film or episode never starts muted.
- Watch next also works over a film you went back to through Now playing.
- The player's Picture size button: Kodi's view modes, for films with black bars.
- A series' source that names another show by its release name goes last and says so.
- A subtitle in your language is looked for again every 15 s for a minute when none came at the start.

**Memory and stability**
- Kodi grew by about 94 MB an hour while a film played (a call that keeps a copy of the playing item in Kodi each time it is made, asked twice a second). It is asked once per film now.
- The poster preload hands Kodi one picture at a time when memory is short, leaving out the video decoder's reserve - on a 2 GB box the system closed Kodi in the night.
- The screensaver could freeze Kodi on waking, and its weekly picture sweep threw away the collection posters the preload had stored.
- Memory is given back between episodes.

**Usenet, badges and more**
- Several Usenet providers, the first the main one (GitHub #43).
- Badge packs: up to 512 filters and longer patterns - FR-Badges' language rules work (GitHub #45).
- Guess It says in its lobby that it needs a TMDB key; the phone window opens without an error (GitHub #44).

**Diagnostics**
- The FPS tile shows Kodi's count with two decimals, and the small tiles beside a video fit their numbers.
- The mode row names the film's frame rate beside the screen's exact rate and how they meet: matched, a frame repeated every so often, or 3:2 pulldown.
- The start box shows Dolby Vision or HDR for such a film while the HDMI still says SDR; LibreELEC CB1 / Hades: Dolby Vision in its RGB tunnel reads as Dolby Vision.

## 9.1.3

Retro games, Guess It and Poker played with phones, what really goes to the TV in the diagnostics - and no more memory filling up after a game.

**Retro, Guess It and Poker (HUB)**
- A new row under the HUB's apps: Retro, Guess It and Poker. Everyone on the TV's Wi-Fi scans one code and plays with their phone - up to 8 phones at once, each one the next player.
- Retro plays free classics that may be shared - Doom, Heretic and Quake (their shareware), Freedoom 1 and 2, Tyrian 2.1, Commander Keen 4, Bio Menace, SkyRoads, One Must Fall 2097, Cave Story, Mr.Boom, Apotris and MeteoRain - and the games in your own folders, with their pictures and consoles. Each download is checked against its known checksum.
- Each phone gets the game's own controller and starts games and opens their menu. MegaNexus' own phone-pads add-on carries the phones into the game on Android, Linux (CoreELEC, LibreELEC) and Windows, Kodi 21 and 22. A Bluetooth controller plays along.
- Guess It: a party quiz from TMDB - films, series and actors from stills, posters, faces, taglines and plots; four answers, points for speed, the scores every five questions and a podium. Phones answer; with no phone, the remote plays. Nothing of the answer shows behind a question.
- Poker: no-limit Texas Hold'em for 2 to 8 players on a 3D table with everyone's name, chips and bets. Each phone holds its own two cards - face up only while a finger is on them - with Fold, Check / Call and Raise (Min, ½ Pot, Pot, All-in). Starting chips, blinds and time to play to choose; the blinds double every 10 hands, and a player whose phone is gone checks or folds after 10 seconds.

**Diagnostics**
- What really goes out to the TV and the receiver, on every system: the signal, its colour format and bits, what the TV and the receiver take, and the audio as it leaves the box (Amlogic, Linux, Android).
- Pixel format in plain words - "YUV 4:2:0 · 10-bit". With a hardware decoder, the bits only when the system or the film's own Dolby Vision metadata gives them, never a guess.
- Dolby Vision profile and pixel format are no longer "Unknown" on CoreELEC avdvplus (GitHub #40).
- LibreELEC's Dolby Vision builds: whether their own engine composes the full enhancement layer (FEL), as CroqueMr's CB1 and LibreELEC Hades report it, and why not when they fall back.

**Stream badges**
- Nuvio badge packs written for JavaScript import: letters and digits of every script and the look-ahead checks of resolution rules (FR-Badges: 238 of its 239 rules; GitHub #41). A rule Kodi cannot run is left out and named, instead of the whole pack being refused.

**Watch Party**
- Relays come from a list MegaNexus publishes, are checked before they are used, are rested when they refuse, and the host shares theirs with everyone in the party.

**Memory and stability**
- Every closed screen - Home, a game, Guess It, Poker - stayed in Kodi's memory until Kodi itself closed, so a box slowed down after a few games. They are now freed as they close, and a game lets go of the phones at once.
- Kodi could crash when Retro closed while a phone was still a controller.
- On Kodi 21 for Windows, Retro, Music and Sport now close properly.

## 9.1.2

Subtitles in the language they say, the right episode first, more of YouTube - and every title in the Library with its logo and plot.

**Subtitles**
- The video's own subtitle track in your language is put on first, before any is looked for.
- A subtitle whose lines are in another language than it is called is passed over for the next one. OpenSubtitles has uploads under the wrong language (a Hungarian one named Croatian, for one). Every language is weighed the same way: by its alphabet, then by its most common words. Serbian and Bosnian are right in either alphabet.
- Autosync no longer moves a subtitle that fits nowhere. A subtitle for another episode was moved by one or two minutes on pure chance; it now stays as it is.
- A subtitle you pick yourself - in MegaNexus' list or in Kodi's own subtitle settings - is never changed by anything automatic afterwards, and subtitles you switch off stay off.

**Sources**
- A series' source whose name says another episode (S02E07 for S2E2, another chapter) goes to the end of the list, marked as such, and Autoplay never takes it first. A debrid torrent plays the file the index named.
- Apple ProRes, DNxHD and CineForm sources go last on TV boxes (Amlogic, Android, ARM): no box decodes them in hardware, and one froze a Fire TV Cube. Started anyway, such a source is stopped at once and the next one plays.

**Library and Calendar**
- Every title under the cursor has its logo, plot, year, kind, genres and TMDB rating - Trakt's, Simkl's and MDBList's cards came with none of them. What MegaNexus was told before shows at once, the rest comes in place while you look (TMDB, else your metadata add-ons).
- The plot keeps to three lines: as wide as before when it fits, across the screen when it does not, and cut at a word with "…" when even that is not enough.

**YouTube**
- Its rows go on as you near their end - they no longer stop after YouTube's first two pages.
- Options in the app's top bar: the titles under the cards and the rows' titles (the app's own), which rows it shows (switched on and off at once), and Kodi's YouTube add-on's video quality, region and language, and Autoplay.
- Rows to add (Options › Rows): Live · News, Sports, Gaming and Music, Documentaries, History, Animals, Kids, DIY & crafts, Fashion & beauty, Anime and Learning.

**CoreELEC cpm, avdvplus and P3i**
- If the picture still goes black after a seek, restart the box once - a full restart, not sleep. A box that ran MegaNexus 9.1.0 or older since its last start keeps the setting that version left until it restarts (GitHub #39).

## 9.1.1

A Calendar, a new Library, Top 10 rows, AniList and MyAnimeList - and no black picture after a seek on CoreELEC cpm / avdvplus.

**Playback**
- A seek, a chapter skip or a resume turned the picture black while the sound went on, on CoreELEC "cpm" and "avdvplus" builds (Ugoos AM6B and others; GitHub #35, #37, #38). MegaNexus set the video driver's black-out (blackout_policy) to 1 before every film and every few seconds; these builds keep the last frame (0) and count on it during a seek. MegaNexus now notes the box's own value once per start and leaves it as it is - it keeps the frame only for small videos (trailers, Sport and IPTV previews), and only on boxes that black out by themselves. Restart the box once after updating.
- The pause screen, 5 s into a pause: the picture, the logo or title, the plot, the clock with when it ends, and the cast (Kodi's dimming kept away; Settings › Playback).
- The now-playing line over the title in the player: "4K · Dolby Vision · Dolby Atmos · English 5.1".

**Calendar**
- New, at the top of Home: the months from this one on as tiles in their own colours, with the year's last two digits in the big numbers; Left / Right past the ends goes a year on or back.
- A day holds what comes out then - your series' episodes and your films (Trakt's calendar when connected), then TMDB's most popular - and after them what you finished that day here, on Nuvio, Trakt and Simkl, each title once. Every day is asked anew.
- Its row at the foot of the screen with the date in the big numbers, Home's posters, and the logo, year and plot of the title under the cursor above them; Up / Down go a day back or on. It opens at once on today: the day is asked while the cursor stands on Calendar.
- The magnifier finds when a title comes out or came out and when you watched it. Options: the titles under the cards and the day's title, the Calendar's own.

**Library**
- One Library for everything you track: a tile for each service (MegaNexus, Trakt, Simkl, MDBList, WeTrakr, AniList, MyAnimeList) with how many titles it holds in the big numbers, each one's sections in place. It opens on the service you left it on.
- Its rows at the foot of the screen, one at a time - Down goes on to the next and from the last round to the first - with the logo, year and plot of the title under the cursor above them.
- The top bar: the magnifier (it searches the Library), Home, Library, Options (Sort, Show, the titles under the cards, the rows' titles), Settings and HUB. Back goes up to Home there.
- Browse all has a picture of its own, here and on Home.

**Home**
- Top 10 rows: any list - trending, popular, most watched, anticipated, a genre - from TMDB, Trakt, Simkl or MDBList, the big numbers in the poster's colour or one colour for all (Big numbers · colour).
- The magnifier before Home in the top bar, Calendar where Search was. On every screen the magnifier searches that screen, the bar stays while the cursor is on it, and each screen has its own name in it.
- Row titles off hides every row's title.

**AniList and MyAnimeList**
- Sign in on the phone page (HUB Settings › Accounts & tracking shows its QR code); an anime episode watched to its end is counted on your lists (the right part of a season, never lowered); their lists are in the Library, their marks on the posters.

**Title pages and menus**
- A long press says what it is about - Episode, Movie, Series or Anime options - with Choose stream manually first; a season's only option is Mark watched.
- An actor's page with who they are (born, died, where, biography), quick to open.
- The ratings of a series' episodes as a heatmap.

**Everywhere**
- The on-screen keyboard goes where the eye goes: a move onto a key the layout hides no longer jumps a row.
- HUB Settings in the order things are set up; Home & library on one page; the whole look in Themes, colours & screensaver.

**Diagnostics**
- Dolby Vision on LibreELEC's x86 builds with Dolby Vision output: FEL or MEL is read from the stream's own RPU, and whether Dolby Vision goes to the TV from what the build reports - it said "no Dolby Vision output" there.

## 9.1.0

Dolby Vision in the right colours after a trailer, every title page opens, a quieter Stremio sync.

**Playback**
- A Dolby Vision or HDR film or episode started after a trailer or a preview could play in the wrong colours, and the TV's refresh-rate switch stayed off afterwards: the setting MegaNexus pauses for small videos was lost when an account sync saved the add-on's settings at the same moment. It is never lost now - it is kept in Kodi's memory as well, and the sync no longer saves an old copy of the settings. If your "Adjust display refresh rate" is off since 9.0.x without you switching it off, switch it on once more.

**Title pages**
- A film or series whose card carries a TMDB id (search, catalogs of some add-ons) had no Play - only "Retry details" - when your metadata add-on answers with the same title under its IMDb id and you have no TMDb key (Power Rangers, 2017). It opens now: the answer counts when its name and kind are the card's, and both ids are kept, so the sources are found too. Another title is still refused (GitHub #36).

**Accounts**
- The Stremio account import leaves out Stremio's own Local Files add-on - it belongs to the computer Stremio runs on, and with it disabled in Stremio Server every sync reported it unavailable (GitHub #33).

## 9.0.9

Continue Watching like the Nuvio apps, your collections as poster rows, YouTube that keeps playing.

**Continue Watching**
- An episode started after the one before it was watched is there - also one started on another device for a few seconds, or one stopped half way right after the previous one ended (they disappeared).
- One order for every card, newest first, as in the Nuvio apps: a show's next episode stands where you watched the show, one out since then at its own day. The next episodes no longer wait at the end of the row; the film you just stopped stays first.
- The next episodes of the days ahead: the season's next one on its day ("Saturday", "20 Nov"), a new season's first within a week. One already out comes before tomorrow's.
- Up to 100 titles of the whole period you chose - it stopped at 50, and showed fewer once its rules had left some out.

**Home rows**
- Show as: each row of your collections as cards (as before) or as poster rows - each collection its own row of posters right on Home, its Movies and Series as two when it has both. HUB Settings › Collections & Home rows › Home rows, or the phone page (Collections).
- Move up / Move down on the TV too. Each row says what it is (Cards, Poster rows, Hidden) and opens its own page - it looked like an On/Off switch.

**YouTube**
- Steady playback for everyone: the YouTube add-on's own quality (up to 1080p, live too) - MPEG-DASH stopped after a minute or a seek on many devices. 4K (DASH) only when you choose it, never on Amlogic boxes; the YouTube add-on's setup wizard no longer switches DASH back on.
- The region and language set in the YouTube add-on count - the row from your region in its language.

**Playback**
- No "Playback failed" box while the next source is tried - only when none of them plays.
- An episode resumed after a source that did not open no longer starts without sound.

**Watchlist and Next episodes**
- Every card has its description.

**Music**
- The picture at the top of an album or artist page has its rounded corners - its mask was missing.

## 9.0.8

No more freezes, Home rows from your tracking, YouTube for your region.

**Freezes and the player**
- Kodi updating MegaNexus from its repository while MegaNexus was open could make the whole box stand still - fixed: nothing in MegaNexus waits on Kodi's main thread any more (stopping or pausing a film, a channel or a song, closing a window, a skin switch, installing an add-on), and the service stops at once when Kodi asks.
- Leaving a film right after Autosync or AI subtitles: nothing of the subtitles touches the player any more while it closes (wrong colours after a Dolby Vision film).
- Leaving a film waits until it is really closed, so its place is saved before the title page reads it.
- Smaller memory use: the intro-skip data of the last 8 shows only.

**Home rows: Watchlist and Next episodes**
- Two new rows, off until you switch them on (HUB Settings › Collections & Home rows › Home rows, or the phone page): your Watchlist and Next episodes - the next episode of every show you watch, also when a new season comes out.
- Each row takes its titles from the service you choose: Trakt, Simkl, MDBList, WeTrakr or all of them (Watchlist); Trakt's Up Next, Simkl or your MegaNexus history (Next episodes). Switched on, a row comes right under Continue Watching and can be moved like the others.
- A show marked watched to the end on any service is not offered again; a show Continue Watching already shows is never there twice.

**Tracking**
- Trakt: the whole watchlist (only its first page came); a film paused in its first minute no longer gets a 422.
- Simkl: an unknown title no longer holds back everything after it; other services' watched marks are no longer written as Simkl's.
- Next episodes in Continue Watching are asked for all shows at once (faster), and a kept episode list is not written again when nothing changed.
- Anime episodes from Nuvio stay episodes (they came back as films).

**Music**
- A film, an episode, an IPTV channel or Live Sport ends the music (a trailer or a YouTube video still pauses it).
- Back on the app's Home goes to its HUB button - what plays goes on; OK on HUB leaves the app.
- The album page no longer blinks when a song starts; an IPTV channel is never taken for a song; the small player's lines never lie over each other.
- Help › Music: Deezer through your own account (Ultra MAX, your ARL), step by step.

**YouTube**
- A row from your region (From Croatia, From Germany...) - its news, music, trailers and more in your language, in turn.
- The other rows as on YouTube, mostly English, this month and ranked for your region - without another region's videos (another script, another country's or language's channels), unless that is your region. No Football row (Sports is there); Cars are car reviews.
- Settings › YouTube › Rows on Home: which rows show. Back on Home goes to the HUB button, the video plays on.

**Backup**
- A backup holds the Music and YouTube apps too (sources, saved songs, artists, playlists, folders, channels) and your own collections kept aside; a music source's link (its ARL or key) only in a full backup.

## 9.0.7

Fixes for Amlogic devices and AFR on YouTube.

**Amlogic devices (Fire TV Cube, CoreELEC)**
- No more freezes or restarts while YouTube songs play: songs come as one whole stream (Settings › YouTube › Steady playback).
- No stall between two songs; a song that cannot play is passed at once.
- The screensaver comes over the music, and stays when the next song starts; the song's video no longer shows through the screens.
- An album's songs sit in their pill (bigger rows).

**AFR**
- The TV no longer switches its refresh rate for the YouTube app's videos, trailers or songs.

**Music**
- The song you choose is the one that plays - one that cannot play says so, it never plays another in its place.
- YouTube: a label's own upload (YouTube-verified) plays too; never a lyric video, a live, remix or sped-up version in place of the song; 4K uploads are left out (their sound did not come).
- First start: choose the artists you follow by part of the world (US, World, Europe, Asia, Balkan), every genre.
- When the queue ends the music goes on with the artist's songs or similar ones; a playlist goes round.

## 9.0.6

Apps on the HUB - YouTube and Music; a new HUB; every add-on used.

**The HUB**
- New tiles: MegaNexus, Channels (IPTV's new name), Live Sport, HUB Settings, Kodi Settings and Power - dark tiles, each with its icon and its words together in its middle, in your theme's colours (the second word, the icon and a soft glow at the foot in the accent); the focused tile lights up and grows. They follow the posters' transparency, as every screen does.
- The apps below them peek from the bottom of the screen; Down lifts the HUB away and the apps rise - YouTube, Music, and Plex, Jellyfin and Emby, which come later. The row stands still, only the cursor goes from app to app; the focused app lights up and grows.

**Music**
- A whole music app on MegaNexus' own Home: Recently played, Your playlists, For you, Your artists, New from your artists, Artists like yours and the charts, in square cards (artists in circles). The first time it asks which artists you follow, by genre - each profile its own, nobody else sees your songs.
- Library (your saved songs, albums, artists and playlists), Search, an artist's albums, singles & EPs, popular songs and fans also like, an album's or a playlist's page.
- The songs play from your sources (Eclipse music add-ons - you add their links, MegaNexus never runs their code and skips encrypted ones), your debrid cloud (the music in your TorBox or Real-Debrid) and, last, YouTube - only the artist's own channel with the same title and length, never an almost-the-same song. The order is yours (Settings › Music › Songs play from).
- Catalogues: Deezer, Apple Music, or Spotify with your own Spotify app. Playlists brought in from Spotify, Deezer and YouTube links, CSV (Exportify, TuneMyMusic, Soundiiz) and M3U files show on the app's Home.
- The music never stops: songs like the last one follow when the queue ends; one song fades into the next, the next started a moment early. Shuffle and Repeat.
- It plays on through all of MegaNexus and under the screensaver. A film, a trailer or a YouTube video pauses it and keeps its place: Play goes on from the same second.
- While a song plays its icon stands by your profile, a ring filling as it goes: Right from any screen's top bar (Up from the HUB's tiles) and OK opens the small player - Previous, Play / Pause, Next, Shuffle, Repeat, a bar to seek and Stop. Now playing shows the song's picture over the whole screen; "Playing from" says where the song comes from.
- Settings › Music and the phone page's Apps tab: sources, playlists, artists you follow, YouTube, your cloud, the order, catalogues, your Deezer profile and music folders.

**YouTube**
- YouTube in MegaNexus' own screen: categories in rows (live, music, gaming, sports, news, trailers, podcasts, football and more), Search, and your channels in circles at the bottom of Home. A card's options open, add or remove its channel.
- OK plays a video small at the top - its title, channel, LIVE, length, views and age beside it - and it plays on while you browse; OK again (or the round play by HUB) opens Kodi's player with Up next, Previous / Next and Autoplay.
- Videos play through Kodi's YouTube add-on, installed and set up before the app opens the first time. Nothing of YouTube is kept once the app closes, except your channels.
- Known: without a sign-in YouTube can send a stream whose sound starts a few seconds after the picture and which stops on a long seek - Kodi's YouTube add-on 7.4.4 and YouTube, not MegaNexus.

**Collections and add-ons**
- Choose what Home shows - your collections, the MegaNexus Catalog or one add-on's catalogs - on the phone (Collections › Home shows) or HUB Settings › Collections & Home rows › Home shows; then show, hide and order its rows and cards as before. Your own collections are kept aside and come back as they were. An add-on that asks a genre on every catalog (AIOMetadata) can be chosen too.
- Every add-on that offers metadata or catalogs is used: search, Browse all, trailers, More like this and Next episode no longer ask one add-on by name (BingeCat's lists and its AI search beside AIOMetadata). A newly added add-on is switched on at once for what it offers.

**Fixes**
- A show saved under two ids (IMDb, TMDB, TVDB) is one show: removed from Continue Watching it stays removed under both, one Next episode card, no stale card at the start (GitHub #31).
- Your Home layout is no longer replaced by an automatic one after going back to the HUB or a restart (GitHub #32).
- Remove from Continue Watching takes the card away at once.
- An IPTV channel no longer shows the music icon by the profile.
- The quick setup's collections follow its add-on when it had to be made again.

## 9.0.5

One Library, AI subtitles you can trust, quicker everywhere.

**One Library**
- Every saved title once - on this device, in the Nuvio account, on Trakt, Simkl, MDBList and WeTrakr - with the marks of every place it is in. The Local, Tracking services and Calendar tabs are gone: Local held only this device's titles (6 of a library of 70), and the Calendar's months never showed in the poster views.
- One row at the top: the places, each with how many titles it holds - choose one to see only its titles (the chosen one in white, the others dimmed) - then the filter (an icon: All, Movies, Series, Anime; in the accent colour while one is on), the order (an icon: recently added, A-Z, year) and the gear. Nothing wears a pill until the cursor is on it, as on Home, and the places stand evenly apart (the numbers' different widths spaced them unevenly). It always opens on everything, and the cards start right under the row.
- Anime: a title kept by an anime id, or in the public anime list MegaNexus keeps (Fribb's) by its IMDb or TMDB id.
- All six marks fit on a poster (WeTrakr, the sixth, did not), and the wide cards carry them too.
- The day a title was added is on its card ("31 Oct"); in the list, in the line beside the picture.
- Back from a film or a title page the Library no longer flashes and the cursor stays on its title: nothing is drawn again unless something changed, and then only what changed, in place.
- The pill of a place goes with the cursor - it stayed behind the chosen place when the cursor went on along the row or down to the cards.
- A saved title carries its marks at once: the Nuvio account it goes to at the next sync, and every tracking service the save reached. A title the account keeps by its TMDB id and this device by its IMDb id is one card.
- This device's files and the media servers are no longer in the Library - they have their own rows on Home.
- The Nuvio account's library sync no longer saves a title twice: a title kept here by its IMDb id and in the account by its TMDB id was taken for two titles, sent to the account again and pulled back (one account held 18 titles twice - Nuvio counted 71, the Library 53).

**AI subtitles**
- **The video's own track first:** the AI button turns on the video's own subtitle in your language whenever it has one (text or pictures), and translates only when it has none. The video's header now says which tracks are its own - Kodi's list took the translation itself for the video's Croatian track.
- **Every line on its own time:** Gemini sometimes slipped one or two lines in an answer, so a line's words came while someone else spoke - out of step, back in step, out again. Every answer is now checked line by line (names, numbers, the music note); one that slipped is asked again in smaller parts, and a line that keeps slipping is asked alone. Letters of a script the translation does not use (three Chinese characters in a Croatian line) are asked again too.
- **The whole film in your language:** no line is left in the original language. A line Gemini keeps getting wrong is asked alone, up to three times with your keys in turn; only when Gemini cannot be reached or its day is used up is the translation kept unfinished, and the next press makes it whole.
- **No sound descriptions:** [Thunder crashing], [Sighs] and the like are left out of every translation; a line that was only that goes, every other line keeps its own time.
- **The whole film:** the video's own subtitles are read to the last line, however slow its server (90 seconds read The Cycle only to 1:33 of 1:52, and nothing said so). A read that still stops short is used, but never kept as finished.
- Translations made before are made again once - they may carry slipped lines.

**Search**
- The add-ons' results show the moment they answer; the pictures chosen in Artwork (TMDB, fanart) follow into the same cards. They were fetched for every result first - on the PC "batman" answered in 1.6 s and showed at 5.7 s.

**Subtitles**
- Hebrew subtitles no longer come garbled ("שלום" was "ùìåí"), nor Arabic, Persian or Urdu ones: their Windows code pages (CP1255, CP1256) were missing from the ones a subtitle in a known language is read in, so such a file was read as Western European. Thanks for the report (#30).

**Out of the film and back**
- The player's Home button leaves the film playing behind MegaNexus, and it stays playing: the mark that it waits there went at the first moment Kodi did not say what played (its windows changing as the player was left), and the film was stopped.
- Now playing at the top of Home takes you back into the film, playing. It asked for Kodi's player while Home was still open, and Kodi refused ("there are active modal dialogs") - Home came straight back. MegaNexus' screens close first now.

**Next episode only at the end**
- Next episode no longer comes at the start of an episode whose file names its chapters wrongly (Marianne: one chapter, "End Credits", for the whole episode). A chapter called Credits counts only when the file has more than one chapter, it is not the first, and it lies in the last ten minutes or the last fifth of the video; an Intro chapter only in the first half.

**Quicker on slower boxes**
- The top row (Home, Search, Settings, HUB) comes the moment the cursor reaches it: the skin shows it by itself. It waited for MegaNexus to say so, which on a Fire TV Cube could take a second or two while later rows or Continue Watching were being worked on.
- A collection's screen opens quicker: a new screen is no longer told what it already is - rows it does not show and where a poster row already stands - each such call waited for Kodi's drawing on the Cube (about half a second of every collection's opening).

## 9.0.4

Know what you are watching.

**In the player**
- As a film or an episode starts, a box of the theme shows for six seconds the mode the display is in (Dolby Vision, HDR or SDR) with the age rating and IMDb's parents guide: sex & nudity, violence, language, alcohol & drugs, frightening scenes. On or off in Settings → Playback.
- Info works in every player: the Info key, or the Info button, opens our player with a panel from the bottom - the title's logo where the player shows it and the plot (a channel's or a stream's description when there is one). It goes by itself after ten seconds. Kodi's own info no longer opens.
- The player's Subtitles button names the subtitle on screen in full.
- IPTV: switching channels in the player no longer lays Kodi's channel banner over the picture.
- IPTV: the channel list no longer stays over the full-screen picture after a switch in the player.

**Home goes round**
- A view with more rows than Home holds (12) no longer turns a page at its 12th row (every row drawn again, the cursor back on the first): Down and Up go on through all of them, one row sliding in after the other. A row not ready yet comes empty and fills as you stay - holding Down goes straight on. Up to 12 rows Home is as before.
- A row that comes round before its titles holds empty cards at once, so held Down passes it instead of stopping there (Kodi cannot put the cursor on an empty list); its titles then take those cards where they stand.
- "Browse all" off: Right through a row that goes on by itself never stops at its end - empty cards wait there while the next titles load and take them where they stand.

**MegaNexus Catalog in place of Cinemeta**
- The built-in metadata add-on is now the MegaNexus Catalog Addon (Nuvio's TMDB catalogs): titles, plots and catalogs in your language and region - English (United States) at first; Settings › Metadata add-ons › MegaNexus Catalog · language & region, or on the phone under the add-on.
- An installed Cinemeta becomes it, with the same switch; Cinemeta's automatic Home becomes its catalogs, as poster rows. It switches itself on only while no other metadata add-on is there.
- Brought in again by a Nuvio import (any language) it stays one add-on, and Settings show the language it came with.
- A row your region leaves empty comes in English: the catalog answers nothing for Prime Video Movies / Series in some regions (Croatia among them). Only once that is proven - the catalog answered, asked again it was still empty, and the English one has titles; a slow or lost connection never moves a row. Checked again after a week.
- Collections & Home rows starts with "Home shows": your collections or the MegaNexus Catalog's, "automatic" when MegaNexus chose it because you have none of your own (it was "Default collections", halfway down the page).

**Setup and help**
- Quick setup · Free streams on the phone page: MegaNexus with PenguPlay - titles and catalogs from the MegaNexus Catalog (TMDB), streams from PenguPlay, no debrid service (PenguPlay asks you to sign in on its page; paste the link it makes). The debrid quick setup stays the main one; both are public services, added beside your own add-ons.
- The user guide follows HUB Settings, explains metadata, catalogs and collections in one place, and answers what the reports asked (Kodi's audio sync, refresh rate and HDR settings, removing a title from the Library, signing in to Nuvio again).

**Sport and IPTV**
- Sport: under the section's name, the event and when it starts in Kodi's own time; times without a zone stay as the add-on wrote them.
- Sport: no second LIVE badge over posters that carry their own.
- Sport: a notice "stream" (a status page) is never played; switching in the player no longer drops back to the HUB.
- IPTV: "OK · Full screen", as in Sport.

**Fixes**
- Kodi could stand still for good on waking from the screensaver: a background worker the screensaver had started kept it from ending, Kodi stopped it by force and locked up. The screensaver now ends its workers the way every MegaNexus screen does.
- The installer puts in only the components of its own version - left-over packages of an older version are never installed over newer ones.
- Posters: a rating poster your add-on gives (BetterPosters, RPDB, ERDB, Top Posters... - Xperience's poster choice) is the poster again. A hidden setting replaced every add-on's poster with MetaHub's plain English one - also a poster in your language - and a new title MetaHub does not have stayed empty. The plain poster now comes in only while the rating poster's service does not answer.
- Library: titles on WeTrakr show in the Library with its mark, and WeTrakr has its count at the top. The Library's copy of the services' lists pulled Trakt, Simkl and MDBList only - a title saved to WeTrakr reached it, but the Library never showed it there.
- Library: WeTrakr's mark is its own yellow "we", not a purple W; at the top the sixth place (WeTrakr, after MDBList) shows with its count - the screen filled five of the six - and the row sits closer to the word Library.
- Posters: an add-on's own picture is never sent through Plex's picture resizer (PenguPlay's sport posters asked a Plex address that is not there and stayed empty); a picture address with /thumb/ or /art/ is no longer taken for a Plex one.

## 9.0.3

- Amlogic boxes: after a Dolby Vision or HDR film or episode every colour of the interface stays right. 9.0.2 kept the film's last frame on the video layer, and the box stayed in that film's colour processing; the frame is now kept only while a trailer, Sport or IPTV preview plays.

## 9.0.2

Smooth and steady: nothing moves under the remote, nothing flashes.

**No flashes**
- Fire TV Cube and other Amlogic boxes (CoreELEC, LibreELEC): the whole picture no longer flashes when a trailer, a Sport or an IPTV preview stops or switches. The box's video driver blacked its video layer out on every stop; while a small video plays it now keeps the last frame, under the interface. Films and episodes black out as before.
- A trailer in the corner is hidden the moment the cursor moves on; it played on for up to a second under the next card.
- Kodi's "Adjust display refresh rate" comes back only once a small video is really gone (it came back halfway through the stop).
- Opening MegaNexus goes straight from the HUB's picture to the opening screen, without the bare wallpaper in between.
- Collections open whole: no empty page, no rows one at a time, the cursor already on its card.

**The cursor stays where you are**
- Continue Watching filling up after a film no longer sends the cursor back to the first card.
- A refresh in the background never moves the cursor, scrolls Home or plays the slide-in again (Kodi showing Home again after a film, the posters wall arriving).

**Fixes**
- A half-watched episode keeps its place: it no longer turns into "Next episode" from the start when the episode before it carries a newer date (GitHub #28).
- Windows with HDR: SDR trailers no longer switch the display to SDR and back (GitHub #29). Other systems are never touched.
- The video wallpaper is removed (settings, screens and code); pictures and slideshows stay.

## 9.0.1

Tracking made right: every service holds the same watch history, each in its own way.

**Same watch history everywhere** (HUB Settings > Accounts & tracking)
- Trakt, Simkl, MDBList and WeTrakr are compared with MegaNexus's own history; each one gets only what it is missing, with the date it was really watched. Nothing is removed and nothing is counted twice; you see what goes where and confirm first.
- Trakt's pauses are kept the same as here: one a later end made old is removed, a real one it lacks is sent (one per series).
- Nuvio and Stremio: a title finished since no longer shows as under way in their Continue Watching.
- Works with any one service too - only MDBList, only Nuvio, only Stremio.
- Anime is numbered the same everywhere: Simkl's episodes (Dragon Ball Z 1-291) are put on their TVDB places (S1-S9).

**Continue Watching**
- A finished title comes back only when it is really watched again (5 minutes, or 3 % where only a share is known); a pause and the end within 12 hours are one viewing.
- Imports keep the real date of a watch, never the time of the import; marks an earlier import had dated itself get their real date back.
- A resume of a few seconds from another app never replaces the end of a title.

**Trakt**
- Every page of the watched lists is read (Trakt pages them since 2026: only the first 100 films and shows were seen), and episodes come from the history.
- The sign-in no longer ends by itself: renewals are taken one at a time, as Trakt's single-use refresh tokens need. A backup restored on another device leaves Trakt for that device to sign in to.
- A film or episode finished while Trakt is signed out is sent with its real time after the next sign-in.
- The resume time uses the file's real length.

**WeTrakr**
- MegaNexus's own WeTrakr app is built in: just Connect and enter the code - no own app needed. The sign-in now finishes by itself on the TV and the phone.
- Now playing, pause and stop are reported while you watch (a resume or a seek moves the place), and an end marks the episode watched.

**Accounts**
- A service that is really signed out says so once, as a Kodi notification - never over a film.
- Backup on the phone: with everything, or without sign-ins.

**Also**
- The subtitle list opens at once and fills while the add-ons answer: add-ons on top, languages by full name on the right, yours first; the film waits while you choose.
- Trailers start at once from the title page and Back goes straight back; Home never stands still while one starts.
- A new Artwork choice is carried out at once behind the loading screen, one picture per title; the screensaver removes pictures not shown for a week, every week.
- Faster posters: a device that kept the old picture path is asked once to switch to vfs.meganexus.

## 9.0.0 Nightly-Stable

The nightly line made stable: everything since 8.0, tested on Android TV, Fire TV,
CoreELEC and PC, in one release.

**Watching**
- Home with Continue Watching, collections and catalog rows, trailers that fade in, and the title under the cursor in big.
- Title pages with ratings, seasons, episodes, cast and *More like this*; search across all metadata add-ons; Library and Calendar.
- Native posters (VFS): pictures through vfs.meganexus (C++), no port and no Python - recommended for everyone (Settings > Performance & image cache > Picture path). A device that kept the old path is asked once whether to switch.
- Trailers start at once from the title page, and leaving one goes straight back to the page - no empty picture in between; a trailer starting on Home no longer holds Home for a moment.
- A new Artwork choice (posters, backgrounds, logos) is carried out at once behind the loading screen: one picture per title, the old ones removed from Kodi's cache. Every week the screensaver removes the pictures not shown for a week.

**Streams**
- Every Stremio and Nuvio add-on by its link; TorBox, Premiumize, Offcloud and Easynews built in.
- Fast source search, stream badges, automatic best-stream choice; a source that does not start is skipped quietly and the next one tried - one message only when none plays.
- Native C++ Usenet player (vfs.meganexus) with your provider and Newznab indexers.

**Subtitles**
- One button searches every subtitle add-on, with the file's hash (OpenSubtitles marks the ones made for exactly your file).
- Autosync lines a subtitle up with the video's own subtitles; a subtitle from online is checked once in the background.
- AI subtitles in your language (Google Gemini, one or two keys): read from the video's own subtitles, shown while they translate, kept for next time.
- Long anime found by their absolute episode number too.
- The subtitle list opens at once and fills while the add-ons answer, like the source list: add-ons on top, languages by their full name on the right, your language first, and where each subtitle comes from. The film waits while you choose.

**Playback**
- Skip intro / recap / outro only with trusted times (TheIntroDB, SkipDB), shown as a pill that empties while the part runs; Next episode card at the right moment (TVmaze as a backup); the next episode loads straight over the film, and leaving asks nothing - it comes back where it started.
- Resume without a sound burst; a stream that breaks off is kept where it stopped, not marked watched.
- Entering and leaving a film never shows the HUB picture; Back stops the film at once; a TV mode switch (subtitles, HDR) never stops it by itself.
- Sport: a stream that does not answer gives way to the next at once; the streams come as soon as one add-on has them.

**Your progress everywhere**
- Nuvio, Stremio, Trakt, Simkl, MDBList and WeTrakr; Nuvio and Stremio sign in again by themselves when their session ends.
- Trakt stays signed in: its single-use renewals are taken one at a time, and a backup restored on another device leaves Trakt for that device to sign in to.
- An account that is signed out for good says so once, as a Kodi notification - never over a film.

**More**
- Watch Party, IPTV and Sport, set-up from the phone, profiles, themes and the screensaver.
- Backup with or without sign-ins, passwords and API keys - on the TV and on the phone.
