# Features

Moonfin builds on the foundation of Jellyfin with targeted improvements for the TV viewing experience. Playback specifics live on their own page, see [Playback and Codecs](Playback-and-Codecs).

## Multi-server and unified library

- **Emby server support** so you can sign in to Emby servers through Emby Connect, not just Jellyfin.
- **Unified Library Mode** combines content from all connected Jellyfin servers into a single view.
- Browse, search, and play across multiple servers, with server badges showing where content came from.
- Cross-server playback with progress tracked correctly per server.
- Favorites, genres, and search aggregate results from every connected server.
- **Quick Connect and fast user switching** from your avatar, with auto-login and last-server memory.

## Seerr integration

Moonfin is the first smart TV client with native Seerr support. Setup goes through the Moonfin server plugin, see [Seerr Setup](Seerr-Setup).

- Browse trending, popular, and recommended movies and shows, filtered by genre, studio, network, or keyword.
- Add Seerr discover rows (Trending, Popular, Upcoming, My Requests, and more) to your home screen.
- Request content in HD or 4K directly from your TV, with smart season selection for shows.
- View all your pending, approved, and available requests, with your remaining request quota and live download progress.
- Request, cancel, report an issue and add to your watchlist right on the normal detail screen, with a status badge, live download progress and per-season availability, so a title your server already has and one it doesn't both open the same way.
- A Seerr shortcuts row on the home screen with Discover, Movies, Series, Requests and Issues tiles.
- Report issues and follow their comment threads, browse collections, and approve or decline requests as an admin.
- Optional NSFW content filtering using Seerr and TMDB metadata.
- Global search includes Seerr results, with backdrop images for a cinematic discovery experience.

## Navigation

- **An in-app on-screen keyboard** with QWERTY, AZERTY and QWERTZ layouts chosen by your language, symbol and number pages, a phone style pad for PINs and ports, long press for accented characters, a cursor you can move, and a paste key. It suggests recent servers, usernames and searches, and there's a setting to hand back to your TV's own keyboard.
- **Sign in that finds your server**, scanning your network instead of only offering servers you typed in, opening on your saved user list, and keeping saved users listed even when the server is unreachable.
- Quick access home button and search.
- Search results grouped into tabs by media type, with your last ten searches offered as chips and game results included.
- Shuffle button for instant random movie or show discovery.
- Genres menu to browse all media by genre in one place.
- Dynamic library buttons that populate from your own libraries, so any library or collection is one click away.
- Folder view with breadcrumb navigation for nested library folders.
- Built-in photo and comic viewer for image and comic libraries.
- **Samsung Smart Hub Preview** lets you jump straight into content from deep-linked cards on the TV's home screen.

## Libraries

- **Group a library into rows** by Genre, Parental Rating, Decade or Studio, set per library. Rating groups run mildest to strongest rather than alphabetically, and decades run newest first.
- **The playlist library groups by what each playlist holds**, splitting into Video, Audio, Audiobook, Book, Photo and Mixed rows.
- **In-library search** that matches sort names, so "Matrix, The" answers to "matrix".
- **A large set of sorts and filters**, including date episode added, play count, and album, artist, track number and random for music, plus filters for in progress, unreleased series, subtitles, trailers, extras and theme songs, quality from SD to 4K and 3D, source media like DVD, Blu-ray and ISO, and faceted genre, rating, tag, year and language pickers that only list what your library actually holds.
- **Show Media Details** and **Hide Backdrops while Browsing** toggles, with library pages showing a crossfading backdrop of the focused item.
- **Liked and Disliked filters** driven by your own ratings.

## Home screen

- **Home layout sync** through the server plugin, so your rows follow you across devices.
- **Since You Watched rows**, up to five of them, built from a local recommender or online TMDB data through the plugin, with a Seerr fallback.
- **Rewatch and Recently Released rows** alongside the Latest rows, which are now called Recently Added.
- **Playlists rows** with sortable ordering, plus Music Artists, Music Albums, Music Playlists, and Continue Listening.
- **Recordings and Live TV rows**, 13 TMDB chart rows, IMDb list rows, and Radarr/Sonarr calendar rows.
- **Progressive loading** renders local rows immediately while slower rows fill in behind them, and all media server traffic shares one request queue with a concurrency cap.
- **Synced hide filters** for Continue Watching and Next Up, plus a max day limit for Next Up.
- **Merge Recent Rows by Type** folds the per-library Recently Added and Recently Released rows into one row per type, deduplicated and sorted by date.
- **A Playlist Order sort** for the playlist and collection rows, so a curated order is honored instead of being re-sorted alphabetically.
- **Duplicate titles collapse** when the same film sits on two servers or in two libraries, keeping the copy that has your watch progress.

## Playback and media control

- **Theme music playback** for shows and movies, with volume control.
- **Pre-playback track selection** so you can pick audio and subtitle tracks before playback starts. Both your audio and subtitle picks are remembered for the rest of a series, matched by what the track is rather than where it sat in the list, so they survive the tracks being reordered.
- **A separate subtitle style for HDR**, since white subtitles read far brighter in HDR than in SDR, with its own size, color, position, opacity, shadow and background.
- **Configurable time labels around the progress bar**, with six slots for elapsed time, total duration, time remaining and a wall clock "Ends at".
- **A clock offset setting** from -12 to +12 hours for TVs that report the wrong time, which shifts every clock in the app including the end time labels.
- **Next episode countdown** with a skip button when the next episode is available.
- **Trickplay preview** thumbnails while scrubbing.
- **Media segment skipping** for intros, credits, and other segments.
- **Remote media keys** for play, pause, fast-forward, rewind, and stop.
- **SyncPlay** for synchronized watch-together playback, using NTP-style clock sync against the server with continuous drift correction.
- **Still watching prompt** that checks in during long sessions.
- **Cinema mode pre-rolls** before your movie starts.
- **Sleep timer** to stop playback after a set time.
- **Subtitle downloads** without leaving the app.
- **In-app trailers** played right inside Moonfin.
- **Music libraries with lyrics**, including albums, artists, playlists, and synced lyrics.
- **OLED burn-in protection** through a screensaver that kicks in during paused or idle playback.

## Live TV and recordings

- **Electronic Program Guide** for browsing live channels, with genre color coding, a filter rail for movies, series, sports, news, kids, premieres and favorites, channel sorting, a date picker, and Now, Earlier and Later controls.
- **DVR recordings** browsing and playback with a single button press.
- **Series recordings** scheduled and canceled right from the guide.

## Retro games

- **Game library, details, and player** built on EmulatorJS and backed by the Moonbase server plugin.
- Needs webOS 5 or Tizen 5 and newer, since the emulator runs on WebAssembly.
- **Save states sync through the server**, so you can pick a game back up on another device.
- Box art comes from the server's Games thumbnail endpoint.

## Details screen

- **A modern detail screen style**, now the default with the classic layout still selectable, including a Details Background Opacity setting, Read More collapsible descriptions, and a focusable Details tab.
- Metadata organized into clear sections for genres, directors, writers, studios, and runtime.
- Taglines shown above the description where available, and cast photos shown as circles.
- Fits more useful information on screen without feeling cramped.
- **Playlist management** to add an item to an existing playlist or create a new one, reorder with left and right, and remove with Delete.
- **Add to Collection** from the details screen.
- **Artwork selector** with d-pad navigation, plus an admin Identify option.
- **Chapters, collections, and media versions** so you can jump to a chapter, see which collections a title belongs to, and pick between versions.
- **Extras and special features** such as behind-the-scenes clips and trailers, when the server has them.
- **Ratings** from Rotten Tomatoes and the community, shown across Browse, Details, the media bar, and libraries.
- **Your own rating**, as a like and dislike, out of five stars, or a score out of ten, shown alongside the other sources.
- **Spoiler-free browsing** with toggles to hide descriptions on the home screen, hide descriptions and taglines on detail screens, and use series artwork in place of episode stills.

## UI and theming

- **Built with Enact/Sandstone**, a React-based framework optimized for TV, with Spotlight navigation.
- **A setup wizard on first run** covering navigation position, media bar style, home rows style and detail screen style, each with a live preview built from your own library artwork. It skips anything already decided, is fully skippable, and can be replayed from Settings.
- **Themes** with a full theme system, four built-in looks (Moonfin, Neon Pulse, Glass and 8-Bit Hero), a Theme Store for community themes, a custom theme menu, and per-device persistence. Glass is a dark frosted look, and its blur only applies while Glass is the theme you have selected.
- **Button customization** for the details row and player controls, synced through the server.
- **Settings search** to jump straight to the setting you're after.
- **Diagnostics log viewer** that can send reports to the server.
- **On-screen notifications** from the Moonbase server plugin.
- **Accent color customization** to personalize the interface.
- **Watched and favorite badges** visible right on the cards.
- **Backdrop blur settings** for the home and details pages.
- **UI scale** to adjust font size for your TV size and viewing distance.
- **Media bar styles** with six options (Moonfin, MakD, Gallery, Banner, Bookshelf and Aya), each with auto-advance and smooth transitions. Aya is a rounded hero frame that floats in the page and keeps the backdrop alive behind it.
- Item details appear in the row, so you do not have to open every title to see what it is.
- Unfocused buttons are transparent rather than distracting, contrast is better, transitions feel responsive, and icons are consistent throughout.

## Performance

- **Automatic performance tuning** detects how capable your TV is and dials the heaviest visual effects up or down, so older sets stay responsive while newer ones keep the full look.
- **Performance mode** lets you choose the tradeoff yourself between Auto, High Quality, Balanced, and Performance.
- **Lighter visuals on weaker hardware**, with background blur reduced or disabled where it would slow things down.
