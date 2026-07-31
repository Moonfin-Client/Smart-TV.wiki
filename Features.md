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
- Report issues and follow their comment threads, browse collections, and approve or decline requests as an admin.
- Optional NSFW content filtering using Seerr and TMDB metadata.
- Global search includes Seerr results, with backdrop images for a cinematic discovery experience.

## Navigation

- Quick access home button and search.
- Search results grouped into tabs by media type, with your last ten searches offered as chips and game results included.
- Shuffle button for instant random movie or show discovery.
- Genres menu to browse all media by genre in one place.
- Dynamic library buttons that populate from your own libraries, so any library or collection is one click away.
- Folder view with breadcrumb navigation for nested library folders.
- Built-in photo and comic viewer for image and comic libraries.
- **Samsung Smart Hub Preview** lets you jump straight into content from deep-linked cards on the TV's home screen.

## Home screen

- **Home layout sync** through the server plugin, so your rows follow you across devices.
- **Since You Watched rows**, up to five of them, built from a local recommender or online TMDB data through the plugin, with a Seerr fallback.
- **Rewatch and Recently Released rows** alongside the Latest rows, which are now called Recently Added.
- **Playlists rows** with sortable ordering, plus Music Artists, Music Albums, Music Playlists, and Continue Listening.
- **Recordings and Live TV rows**, 13 TMDB chart rows, IMDb list rows, and Radarr/Sonarr calendar rows.
- **Progressive loading** renders local rows immediately while slower rows fill in behind them, and all media server traffic shares one request queue with a concurrency cap.
- **Synced hide filters** for Continue Watching and Next Up, plus a max day limit for Next Up.

## Playback and media control

- **Theme music playback** for shows and movies, with volume control.
- **Pre-playback track selection** so you can pick audio and subtitle tracks before playback starts, with the subtitle choice remembered across plays and episodes.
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

- **Electronic Program Guide** for browsing live channels with program information, in a much simpler interface.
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

## UI and theming

- **Built with Enact/Sandstone**, a React-based framework optimized for TV, with Spotlight navigation.
- **Themes** with a full theme system, built-in themes including 8-Bit Hero, a Theme Store for community themes, a custom theme menu, and per-device persistence.
- **Button customization** for the details row and player controls, synced through the server.
- **Settings search** to jump straight to the setting you're after.
- **Diagnostics log viewer** that can send reports to the server.
- **On-screen notifications** from the Moonbase server plugin.
- **Accent color customization** to personalize the interface.
- **Watched and favorite badges** visible right on the cards.
- **Backdrop blur settings** for the home and details pages.
- **UI scale** to adjust font size for your TV size and viewing distance.
- **Media bar styles** with five options (Moonfin, MakD, Gallery, Banner, and Bookshelf), each with auto-advance and smooth transitions.
- Item details appear in the row, so you do not have to open every title to see what it is.
- Unfocused buttons are transparent rather than distracting, contrast is better, transitions feel responsive, and icons are consistent throughout.

## Performance

- **Automatic performance tuning** detects how capable your TV is and dials the heaviest visual effects up or down, so older sets stay responsive while newer ones keep the full look.
- **Performance mode** lets you choose the tradeoff yourself between Auto, High Quality, Balanced, and Performance.
- **Lighter visuals on weaker hardware**, with background blur reduced or disabled where it would slow things down.
