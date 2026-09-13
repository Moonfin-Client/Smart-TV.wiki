# Features

Moonfin builds on the foundation of Jellyfin with targeted improvements for the TV viewing experience. Playback specifics live on their own page, see [Playback and Codecs](Playback-and-Codecs).

## Multi-server and unified library

Sign in to more than one server and browse everything as one library.

- **Emby server support**, including sign-in through Emby Connect.
- **Unified Library Mode** combines content from all connected Jellyfin servers into a single view, with server badges showing where content came from.
- Browse, search, favorites, and genres aggregate results from every connected server, and progress is tracked correctly per server.
- **Quick Connect and fast user switching** from your avatar, with auto-login and last-server memory.

## Seerr integration

Moonfin is the first smart TV client with native Seerr support. Setup goes through the Moonfin server plugin, see [Seerr Setup](Seerr-Setup).

- Browse trending, popular, and recommended movies and shows, filtered by genre, studio, network, or keyword.
- Add Seerr discover rows (Trending, Popular, Upcoming, My Requests, and more) to your home screen.
- Request content in HD or 4K directly from your TV, with smart season selection for shows.
- Request, cancel, report an issue, and add to your watchlist right on the normal detail screen, with a status badge, live download progress, and per-season availability.
- View all your pending, approved, and available requests, with your remaining request quota.
- A Seerr shortcuts row on the home screen with Discover, Movies, Series, Requests, and Issues tiles.
- Report issues and follow their comment threads, browse collections, and approve or decline requests as an admin.
- Optional NSFW content filtering, and Seerr results in global search.

## Navigation

- **An in-app on-screen keyboard** with QWERTY, AZERTY, and QWERTZ layouts chosen by your language, symbol and number pages, a phone-style pad for PINs and ports, long press for accented characters, a movable cursor, and a paste key. It suggests recent servers, usernames, and searches, and there is a setting to hand back to your TV's own keyboard.
- **Sign-in that finds your server**, scanning your network instead of only offering servers you typed in, and keeping saved users listed even when the server is unreachable.
- Search results grouped into tabs by media type, with your last ten searches offered as chips and game results included.
- A shuffle button for instant random discovery, and a genres menu to browse all media by genre in one place.
- Dynamic library buttons that populate from your own libraries, so any library or collection is one click away.
- Folder view with breadcrumb navigation, plus a built-in photo and comic viewer.
- **Samsung Smart Hub Preview** lets you jump straight into content from deep-linked cards on the TV's home screen.

## Libraries

- **Group a library into rows** by Genre, Parental Rating, Decade, or Studio, set per library. Rating groups run mildest to strongest, and decades run newest first.
- **The playlist library groups by what each playlist holds**, splitting into Video, Audio, Audiobook, Book, Photo, and Mixed rows.
- **In-library search** that matches sort names, so "Matrix, The" answers to "matrix".
- **Liked and Disliked filters** driven by your own ratings.
- **Show Media Details** and **Hide Backdrops while Browsing** toggles, with library pages showing a crossfading backdrop of the focused item.

<details>
<summary><b>Advanced:</b> the full set of sorts and filters</summary>

Sorts include date episode added, play count, and album, artist, track number, and random for music. Filters cover in progress, unreleased series, subtitles, trailers, extras and theme songs, quality from SD to 4K and 3D, and source media like DVD, Blu-ray, and ISO. The faceted genre, rating, tag, year, and language pickers only list what your library actually holds.

</details>

## Home screen

- **Home layout sync** through the server plugin, so your rows follow you across devices.
- **Since You Watched rows**, up to five of them, built from a local recommender or online TMDB data through the plugin, with a Seerr fallback.
- **Rewatch and Recently Released rows** alongside Recently Added.
- **Playlists rows** with sortable ordering, plus Music Artists, Music Albums, Music Playlists, and Continue Listening.
- **Recordings and Live TV rows**, 13 TMDB chart rows, IMDb list rows, and Radarr and Sonarr calendar rows.
- **Synced hide filters** for Continue Watching and Next Up, plus a max day limit for Next Up.

<details>
<summary><b>Advanced:</b> how the home screen loads and dedupes</summary>

- **Progressive loading** renders local rows immediately while slower rows fill in behind them, and all media server traffic shares one request queue with a concurrency cap.
- **Merge Recent Rows by Type** folds the per-library Recently Added and Recently Released rows into one row per type, deduplicated and sorted by date.
- **A Playlist Order sort** for the playlist and collection rows, so a curated order is honored instead of being re-sorted alphabetically.
- **Duplicate titles collapse** when the same film sits on two servers or in two libraries, keeping the copy that has your watch progress.

</details>

## Playback and media control

- **Pre-playback track selection**, with your audio and subtitle picks remembered for the rest of a series.
- **Trickplay preview** thumbnails while scrubbing, and **media segment skipping** for intros and credits.
- **Next episode countdown**, a **still watching prompt**, **cinema mode pre-rolls**, and a **sleep timer**.
- **Theme music playback** for shows and movies, with volume control.
- **Subtitle downloads** and **in-app trailers** without leaving the app.
- **A separate subtitle style for HDR**, since white subtitles read far brighter in HDR than in SDR.
- **Configurable time labels around the progress bar**, with six slots for elapsed time, total duration, time remaining, and a wall clock "Ends at".
- **Remote media keys** for play, pause, fast-forward, rewind, and stop.
- **SyncPlay** for synchronized watch-together playback.
- **Music libraries** with albums, artists, playlists, and synced lyrics.
- **OLED burn-in protection** through a screensaver during paused or idle playback.
- **A clock offset setting** from -12 to +12 hours for TVs that report the wrong time.

## Live TV and recordings

- **An Electronic Program Guide** with genre color coding, a filter rail for movies, series, sports, news, kids, premieres, and favorites, channel sorting, a date picker, and Now, Earlier, and Later controls.
- **DVR recordings** browsing and playback with a single button press.
- **Series recordings** scheduled and canceled right from the guide.

## Retro games

- **Game library, details, and player** built on EmulatorJS and backed by the Moonbase server plugin.
- Needs webOS 5 or Tizen 5 and newer, since the emulator runs on WebAssembly.
- **Save states sync through the server**, so you can pick a game back up on another device.
- Box art comes from the server's Games thumbnail endpoint.
- Moonfin provides no games or BIOS files. They come from a library you assemble on your own server. The full disclaimer is on the plugin's [Retro Games](https://github.com/Moonfin-Client/Plugin/wiki/Retro-Games) page.

## Details screen

- **A modern detail screen style**, now the default with the classic layout still selectable, including a Details Background Opacity setting, Read More collapsible descriptions, and a focusable Details tab.
- Metadata organized into clear sections for genres, directors, writers, studios, and runtime, with taglines above the description and circular cast photos.
- **Playlist management** to add an item to a playlist or create a new one, reorder, and remove.
- **Add to Collection**, an **artwork selector**, and an admin Identify option.
- **Chapters, collections, and media versions**, so you can jump to a chapter, see which collections a title belongs to, and pick between versions.
- **Extras and special features** such as behind-the-scenes clips and trailers, when the server has them.
- **Ratings** from Rotten Tomatoes and the community, plus **your own rating** as a like and dislike, out of five stars, or a score out of ten.
- **Spoiler-free browsing** with toggles to hide descriptions on the home screen and detail screens, and to use series artwork in place of episode stills.

## UI and theming

- **Built with Enact/Sandstone**, a React-based framework optimized for TV, with Spotlight navigation.
- **A setup wizard on first run** covering navigation position, media bar style, home rows style, and detail screen style, each with a live preview built from your own library artwork. It skips anything already decided, is fully skippable, and can be replayed from Settings.
- **Themes**: four built-in looks (Moonfin, Neon Pulse, Glass, and 8-Bit Hero), a Theme Store for community themes, a custom theme menu, and per-device persistence. Glass is a dark frosted look, and its blur only applies while Glass is selected.
- **Media bar styles** with six options (Moonfin, MakD, Gallery, Banner, Bookshelf, and Aya), each with auto-advance and smooth transitions. Aya is a rounded hero frame that floats in the page and keeps the backdrop alive behind it.
- **Button customization** for the details row and player controls, synced through the server.
- **Settings search** to jump straight to the setting you're after.
- **Accent color customization**, **UI scale** for your viewing distance, **backdrop blur settings**, and **watched and favorite badges** right on the cards.
- Item details appear in the row, so you don't have to open every title to see what it is.
- **A diagnostics log viewer** that can send reports to the server, and **on-screen notifications** from the Moonbase server plugin.

## Performance

- **Automatic performance tuning** detects how capable your TV is and dials the heaviest visual effects up or down, so older sets stay responsive while newer ones keep the full look.
- **Performance mode** lets you choose the tradeoff yourself: Auto, High Quality, Balanced, or Performance.
- Background blur is reduced or disabled on weaker hardware, where it would slow things down.
