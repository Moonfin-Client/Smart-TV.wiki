# Features

Moonfin builds on the foundation of Jellyfin with targeted improvements for the TV viewing experience. Playback specifics live on their own page, see [Playback and Codecs](Playback-and-Codecs).

## Multi-server and unified library

Sign in to more than one server and browse everything as one library.

- **Emby server support**, including sign-in through Emby Connect.
- **Plex server support.** Sign in with the code at plex.tv/link, a QR code for a phone that's signed in to Plex, or your Plex password. Plex Home users switch in with their PIN, servers come from your Plex account and are found on your network, and Moonfin picks the best address for each one, local first and relay last. Direct play, transcodes, subtitles, trickplay, theme music, and Live TV from the server's tuners and Plex's free channels all work. Plex keeps no trailer links, so trailers come from a YouTube search. SyncPlay and personal ratings aren't available on Plex servers. The Moonbase features come from Moonbase for Plex, a companion service that runs next to Plex Media Server: Seerr, sign-in PINs, log uploads, similar items, custom and chart rows, anime markers, games, smart search, Watching on MDBList, poster labels, the seasonal row, the Calendar and Watch Parties. Moonfin looks for it on port 32500 of the Plex server's host, and **Moonbase Address** under Settings > Account > Settings Sync points it somewhere else.
- **Multi-Server Libraries** combines content from all connected Jellyfin servers into a single view, with server badges showing where content came from.
- **Merge Libraries by Type** (off by default) shows every server's movie libraries as one Movies library and their show libraries as one TV Shows library. A title several servers hold is listed once, with a badge for how many have it, and opening it asks which server's copy to use. Marking it watched or a favorite changes every copy. It's under Settings > Appearance > Libraries and only shows while Multi-Server Libraries is on.
- Browse, search, favorites, and genres aggregate results from every connected server, and progress is tracked correctly per server.
- **Add Server** asks how you'd like to connect (a Jellyfin, Emby or Silo address, Plex or Emby Connect), and shows the server it found with its version before you sign in.
- **Quick Connect with a QR code** on Jellyfin 10.9 and newer, so a phone that's signed in approves the code with one tap, plus fast user switching from your avatar, auto-login and last-server memory.
- **A Time's up screen** when a Jellyfin user's access schedule ends. Playback stops and the screen says when the account can be used next, with a Switch User button. A refused sign in says the account can't sign in right now instead of calling it a wrong password.

## Silo

Moonfin talks to Silo servers through Silo's own API.

- **Add a Silo server by its address**, or pick it from the servers Moonfin finds on your network, where it looks on ports 8080 and 8090. If the server's API doesn't match this version of Moonfin, it says whether to update Moonfin or Silo.
- **Sign in with a password or a code.** Quick Connect shows Silo's 8-digit code and a QR code for its approval page, and replaces a code that runs out. A temporary password asks you to choose a new one, and a rate limit or a busy server says how long to wait.
- **Household profiles.** Every profile on the account is saved as a user, and Switch User opens after sign-in so the household can pick. Profile PINs are Silo's own, and Settings > Account > **PIN Code** sets, changes or removes them on the primary profile or as an admin. Untick **Remember PIN on this device** and the profile asks for its PIN at every start, return and switch.
- Libraries come in the profile's order with Silo's sorts and filters, and Continue Watching, Next Up, Latest and Recently Released come from Silo. Silo's own Home sections, like Recommended for you, can be added in the Rows editor, and the seasonal row is Silo's Seasonal Picks.
- Silo plans each stream. Skip markers, seek previews, chapters and theme music all work, a series' audio and subtitle picks sync with Silo, and Shuffle uses Silo's own shuffle.
- Favorites, watched state, ratings, hides and personal collections save to Silo. A like is five stars and a dislike is one.
- **Requests** use Silo's own requests, with no Seerr needed, and the Upcoming rows read Silo's calendar. A request that failed can be removed from the Requests screen.
- **Report Issue** on a title's page tells the Silo admins what's wrong with it, and the Requests page has an Issues tab where you can follow your reports.
- **Sync to audio** in the player's Subtitles menu has the Silo server listen to the audio and move the subtitles to match. It can take a few minutes on a long video.
- **Moonbase for Silo**, the Moonbase plugin installed in Silo, brings settings sync, server messages, themes, avatars, ratings, studio logos, reviews and log uploads.
- **Silo's own Watch Party** takes SyncPlay's place, with no Moonbase needed. See [Watch Parties](#watch-parties).
- Silo admins get Identify, Refresh Metadata and Change Artwork on movies, shows, seasons and episodes.
- Sign Out on any Silo profile signs the whole Silo account out.
- Messages, pause, resume and stop from Silo's dashboard work while you're watching. When an admin ends your playback, the player closes and says the playback was ended on the Silo server.
- Live TV, music, playlists, SyncPlay and retro games aren't available on Silo, and other apps can't control the TV through it. Live updates and the Watch Party on LG and Samsung need a recent Silo build.

## Seerr integration

Moonfin is the first smart TV client with native Seerr support. Setup goes through the Moonfin server plugin, see [Seerr Setup](Seerr-Setup).

- Browse trending, popular, and recommended movies and shows, filtered by genre, studio, network, or keyword. Discover and Browse follow Moonfin-Core's TV layout, with status dots on posters, and Discover draws Modern rows unless your Home rows are Classic, spaced by Home's **Row Padding** and **Expanded Rows**.
- Add Seerr discover rows (Trending, Popular, Upcoming, My Requests, and more) to your home screen, including the custom Discover sliders a Seerr admin adds.
- **One request sheet** with Request and Request 4K, season pills with All Seasons, ticks on seasons you already have, your remaining requests, and the advanced options for server, quality profile and root folder. Deleted and blocklisted seasons can be requested again.
- Request, cancel, report an issue, and add to your watchlist right on the normal detail screen, with round buttons on the poster, a status badge, live download progress, and per-season availability. Season and episode pages get the same actions, and Report Issue starts on that season and episode. **Show Seerr Availability Badges** (on by default) turns the status on posters and seasons on or off, and **Badge Style** shows it as a corner badge or a banner across the poster.
- **Streaming on** lists the subscription services Seerr has for the title in your region, in every detail style. **Streaming services** under Settings > Appearance > Details Page > Sections hides it.
- Seerr's Recommendations and Similar titles on the detail screen, and a Trailer button on titles that are only on Seerr.
- **Show Missing Collection Items** (on by default) adds the films a collection is missing, taken from Seerr, in release order with a badge. Selecting one opens its request page. Both toggles are under Settings > Integrations > Seerr.
- View all your pending, approved, and available requests as a poster grid with the type, status, requester, and date, plus a download bar that counts up (like 1.6 GB of 4.4 GB) and then shows Importing. Your remaining request quota is there too.
- **See why a download is stuck.** The download bar says Stalled, Queued, Download failed, Paused or Downloaded, waiting for import. With Moonbase it reads the Radarr or Sonarr queue and shows the reason, like Import blocked or Not found yet, and admins get **Get a different release**.
- **Seerr notifications**, New Request Notifications (for request managers), Request Updates and Issue Updates, are switches under Settings > Integrations > Notifications.
- **A Watchlist tab** in Favorites lists your Seerr watchlist, or Silo's, and opens each title's request page.
- **Seerr on Plex** works through Moonbase for Plex and signs in with your Plex account. On Silo, the same screens use Silo's own requests.
- A Seerr shortcuts row on the home screen with Discover, Movies, Series, Requests, and Issues tiles.
- Report issues and follow their comment threads, browse collections, and approve or decline requests as an admin.
- Optional NSFW content filtering, and Seerr results in global search.

## Calendar

A calendar of what's coming up in Sonarr and Radarr and what aired recently, with what's already in your library marked. Your server admin connects Sonarr and Radarr through the Moonfin server plugin first, see [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the plugin wiki. It needs Moonbase 3.1.0 with Seerr set up, or Moonbase for Plex.

- A **Calendar** button sits next to Seerr in the navigation bar or sidebar.
- Two styles. **Agenda** splits the screen in half, with the list of days on the left and a preview of the focused entry on the right. **Countdown** leads with a timer to the next thing to air, over rows of what's coming up this week and what's ready to watch.
- **Full calendar** opens a month grid with the picked day's entries beside it.
- Tags for series premieres, new seasons and finales, plus **In library**, and **Missing** for anything that aired but isn't on the server.
- Play what's on the server, open the series or movie, or open the Seerr page of anything you don't have, with an optional **Request** button.
- Filters for episodes, movies, specials, cinema, digital and physical releases, libraries and unmonitored titles, and **My shows** for the series you favorited or started. **Spoiler safe** hides episode titles and stills for shows you're behind on.
- The Upcoming rows on the home screen can end with a **See All** card that opens the month, and the end of an episode can say when the next one airs.
- **Date Format** under Settings > General > Clock switches dates between Locale Default, Month / Day and Day / Month.

## Navigation

- **An in-app on-screen keyboard** in four styles under Settings > General > **Keyboard Style**: Docked (the default, along the bottom of the screen), Glass, Classic, and Native, which hands over to the TV's own keyboard. QWERTY, AZERTY, and QWERTZ layouts are chosen by your language, with symbol and number pages, a phone-style pad for PINs and ports, long press for accented characters, a movable cursor, and a paste key. It suggests recent servers, usernames, and searches, and a **Show password** chip above the keys shows or hides what you've typed in a password field. On Xbox the controller has the Xbox keyboard's shortcuts.
- **Sign-in that finds your server**, scanning your network for Jellyfin, Emby, Plex and Silo instead of only offering servers you typed in, and keeping saved users listed even when the server is unreachable.
- **Who's watching and Switch User are a carousel.** Left and Right move through the faces, and a line under each says whether it's signed in on this device or needs a password or PIN.
- **Holding a direction moves on every repeat of the remote**, and focus stops as soon as you let go. On LG, resting the Magic Remote pointer near the edge of a row or page scrolls it.
- **Choose an avatar** in the account menu, which opens from your picture in the navigation bar, sets your profile picture from a set of people and animals. It needs Moonbase and works on Jellyfin, Emby and Silo, but not yet with Silo on Fire TV and Xbox. Your account also has to be allowed to change its picture.
- **Navigation bar styles** under Settings > Appearance > Navigation Bar. **Top Bar Style** is Classic, Tabline, plain text tabs with an underline, or Atlas, tabs that open a panel with shortcuts and artwork. **Sidebar Style** is Classic, Reel, a wheel that turns through the destinations, or Mosaic, a panel of tiles with your library's artwork.
- Search results grouped into tabs by media type, with your last ten searches offered as chips and game results included. While some sources are still answering, Search says which ones.
- **Surprise Me** in the navigation bar picks something to watch. Answer a few quick questions, like movie or show, how much time you have and which genre, or leave them open. **Not this one** moves on to another pick. There's also a genres menu to browse all media by genre in one place.
- **Long press any card** for a quick menu with Play or Resume, Restart on something you've started, Mark as Watched or Unwatched, Hide from Continue Watching, Hide from Next Up, favorites, Add to Collection, and Add to Playlist. Episodes add Go to Season and Go to Series, and Remove from Collection and Remove from Playlist show up whenever the item is in one. Admins on Jellyfin also get Refresh Metadata, Identify, and Change Artwork, and so do Silo admins on movies, shows, seasons and episodes. On Emby, hiding from Continue Watching keeps your progress.
- **A Favorites Home View** with a tab for each kind of favorite (Movies, Series, Episodes, Collections, People, Music Videos, Artists, Albums, and Songs), a **Watchlist** tab for your Seerr or Silo watchlist, and a line of details over the focused item's backdrop. The older grid is still there as Library View, under **View style** in the Favorites settings.
- Dynamic library buttons that populate from your own libraries, so any library or collection is one click away. **Show Libraries Individually** under Settings > Appearance > Navigation Bar gives each library its own button on the top bar or sidebar, with an icon for its type.
- Folder view with breadcrumb navigation, switched on per library in Sort & Filter, plus a built-in photo viewer. Leaving a video or photo opened from a folder goes back to that folder.
- **A photo and video slideshow.** OK on a photo shows a Slideshow button. Photos crossfade, and videos in the folder play in full. **Slideshow Interval**, **Play Videos in Slideshow** and **Video Sound in Slideshow** are under Settings > Appearance > Libraries > Photos. OK on a video in the photo viewer plays it in the player and comes back to the viewer after, except in a SyncPlay group or a watch party.
- **Samsung Smart Hub Preview** lets you jump straight into content from deep-linked cards on the TV's home screen.

## Libraries

- **Video Library Style** under Settings > Appearance > Libraries: Classic, the original header with a row of icons, Modern, with search, sort, group and filters in one labeled bar over a letter row, or Docked, with them in a panel down the left side. It syncs through Moonbase.
- **Sort & Filter, Group By and Display are separate dialogs**, like on the other clients, and the sorts follow the library type, such as Album Artist and Track Number for music, Date Episode Added for shows, and Folders First in folder views.
- **Group By** splits a movie or TV library by Decade, Genres, Parental Rating, or Studio, set per library. A vertical library gets a tab for each category over its grid, and a horizontal one gets a row for each. Rating groups run mildest to strongest, and decades run newest first.
- **Show Alphabet** in Sort & Filter adds a letter bar that jumps to the first title under a letter while the library is sorted by name.
- **Filters stay with each library**, along with its sort, Group By and Folder View, so leaving and coming back keeps what you picked.
- **A Display dialog** for the scroll direction, Poster, Thumbnail, or Banner cards, the poster size and grouping, plus playlist types in a playlist library. Poster sizes sync through Moonbase, one for libraries and one for playlists, and follow your Home card size until you pick one.
- **Titles Under Posters** under Settings > Appearance > Libraries hides the names under library cards, synced through Moonbase.
- **Hide Watch Progress** and **Hide Unwatched Count** under Settings > Appearance > Libraries take the progress bar and the unwatched badge off library posters, like the pair for Home.
- **The playlist library groups by what each playlist holds**, splitting into Video, Music Video, Audio, Audiobook, Book, Photo, and Mixed rows.
- **Group Items into Collections** (off by default) folds movies and series into their collections when you browse libraries and genres. It's under Settings > Appearance > Libraries.
- **In-library search** that matches both names and sort names, so "Matrix, The" answers to "matrix", and Korean and Chinese titles come up too.
- **Plex playlists** show up as a library.
- **Show Original Title** under Settings > Appearance > Libraries shows a title's original name when it differs from the translated one.
- **Liked and Disliked filters** driven by your own ratings.
- **Show Media Details** and **Library Backdrops** toggles, with library pages showing a crossfading backdrop of the focused item.
- **Videos in a library grid get a play badge** with their length, so home video clips don't look like photos.

<details>
<summary><b>Advanced:</b> the full set of sorts and filters</summary>

Sorts include date episode added, play count, and album, artist, track number, and random for music. Filters cover in progress, unreleased series, subtitles, trailers, extras and theme songs, quality from SD to 4K and 3D, and source media like DVD, Blu-ray, and ISO. The faceted genre, rating, tag, year, and language pickers only list what your library actually holds.

</details>

## Music

- **A music player** with the art and track details on the left, and synced lyrics on the right when a track has them, or Up Next in their place. One button swaps between the two.
- **Music keeps playing while you browse.** Leave the player and a mini player hangs under the top navigation bar, or opens as a card on the sidebar, with controls for the music. Trailers and card previews wait until the music ends.
- **Music Library Style** under Settings > Appearance > Libraries: Classic is rows under a Jump Back In card, Quick Access starts with a grid of your recent albums and playlists, and Immersive, the default, leads with the album you're listening to. Artists, Albums, Songs, Playlists, Genres and Favorites each open their own screen.

## Books and comics

- **EPUBs open in a paginated reader** that handles right to left books, shows the minutes left in the chapter, and saves your place the same way jellyfin-web does, so it carries between the two. Its menu has Contents, Bookmarks, a progress scrubber, and page settings for theme, font, size, spacing, margins, justify, bold, brightness and warmth.
- **Comics** in CBZ and CBT remember their page and load pages as they're needed, with right to left reading, an invert button and a switch to keep the controls up.
- **CBR, CB7 and PDF** open on newer TVs, and older TVs say the format needs a newer TV. The PDF reader has an Invert Colors switch that only inverts the page.
- **Book Library Style** under Settings > Appearance > Libraries: Classic is shelves under a featured title, Reading Room leads with what you're reading on large cards, and Bookstore, the default, browses the whole library in a grid.
- **A page for each book series**, with the first unread book's details and the series' books listed. Turn on **Treat Book Folders as Series** under Settings > Appearance > Libraries if your series are folders. Book libraries get a **Folders** entry, and a book in a series gets **Go to Series**.

## Home screen

- **Home layout sync** through the server plugin, so your rows follow you across devices. Picked collections, genres and playlists are rows in that layout, named the same way as on Moonfin-Core and Roku.
- **The Rows editor** under Settings > Appearance > Home Screen > **Rows** lists the rows you have on at the top in Home's order, and the rest grouped under General, Collections, Favorites, Genres and Studios, Playlists, Seerr, IMDb, TMDB, Streaming Services, MDBList and JustWatch. Live TV rows hide when the server has no channels. IMDb, TMDB, MDBList, JustWatch and Upcoming rows have no switches of their own and are listed whenever Moonbase can fill them.
- **Row Type** under Settings > Appearance > Home Screen > **Rows** picks how the rows look: Carousel, the default, where a large panel under each row's posters shows the focused title's backdrop, details, ratings, video and audio formats and overview, Modern, with larger cards and titles underneath, or Classic, compact with more rows on screen. **All rows** at the top sets it for every row, along with the **Image Type**, and each row's own page can follow that or have its own type, image type and details.
- **Media Type Badges** under Home Screen picks when the Movie and Series labels show on cards from outside lists: Always, Mixed Rows Only or Never.
- **Media Preview** under Settings > Appearance > Home Screen picks Off, Media Preview, a short clip of the focused card after about a second, or Trailer Preview, the whole trailer on the card. It's off by default, has Preview Audio and Preview Volume, and isn't offered on Tizen 3.0 and older, webOS 4 and older, or with Performance set to Performance.
- **Peek Home Rows** (off by default) shows the top half of the first row along the bottom of the media bar. It's under Home Screen > Media Bar.
- **Poster labels** a Moonbase admin sets up, like 4K, HDR or Atmos, show on movie and episode posters on Jellyfin, Emby and Plex. **Poster Labels** under Settings > Appearance > Display turns them off.
- **A Watching on MDBList row** shows what MDBList users are watching right now, with live viewer counts, and refreshes every 5 minutes. Titles in your library open there, and the rest open in Seerr. It needs an MDBList key.
- **See All cards** at the end of each library's Latest row, every Moonbase collection row and the Upcoming rows.
- **Hide Watch Progress** and **Hide Unwatched Count** under Home Screen > Looks take the progress bar and the unwatched badge off Home row posters, and **Hide Watched** under Row Options > Recently Added and Released takes watched titles out of those rows and the matching media bar sources.
- **Home Screen Backdrop** is Off, Full Screen (the default), Corner, which fades from the top right, or Top, which fades from the top toward the middle.
- **Since You Watched rows**, up to five of them. Their **Recommendation Source** picks Moonfin Recommends (scores your own library), Server Recommends (your media server's own picks), TMDb Similarity (TMDB data through the plugin or Seerr), or Hybrid (the server's picks, topped up from your library). It's under Settings > Appearance > Home Screen > Row Options.
- **Rewatch, Recently Released and On Now rows** alongside Recently Added. On Now lists up to twenty programs airing right now and tunes the one you pick.
- **Playlists rows** with sortable ordering, plus Music Artists, Music Albums, Music Playlists, and Continue Listening.
- **Recordings and Live TV rows**, 13 TMDB chart rows, IMDb list rows, and the Upcoming rows from Radarr and Sonarr, which need Moonbase 3.1.0 and skip what's already on the server unless you turn that off under Upcoming Calendars. IMDb, TMDB and Seerr rows can be sorted by list order, name, release date, rating, popularity or shuffle, and custom rows come back in your interface language.
- **MDBList, JustWatch and more TMDB rows**: MDBList's Most Watched This Week and This Year, Most Anticipated and Streaming Chart rows for movies and shows, JustWatch's Top Streaming Movies and Shows Today, and TMDB's Trending All (Daily), Korean Dramas, Popular Anime, New Digital Releases, Hidden Gems and Popular on Netflix, Prime Video, Disney+, HBO Max, Apple TV and Paramount+. The MDBList and JustWatch rows need an MDBList key, and everything but the MDBList rows and Trending All (Daily) needs Moonbase 3.1.1.
- **Continue Watching and Next Up** have a synced **Default Action** (Go to Details or Play immediately), synced hide filters, and a max day limit for Next Up.
- **Separate ratings settings** for Home rows and the media bar, apart from the details page's.
- **Card Size** from Small to Grandparents, and **Row Padding** for how close the rows sit.

<details>
<summary><b>Advanced:</b> how the home screen loads and dedupes</summary>

- **Progressive loading** renders local rows immediately while slower rows fill in behind them, and all media server traffic shares one request queue with a concurrency cap. Collection, genre and playlist rows below the first eight load as focus comes near them, and every row loads 15 more cards as focus nears its end, up to 100.
- **Home stays loaded** behind Details and libraries, so Back is instant and lands on the card you opened.
- **Merge Recent Rows by Type** folds the per-library Recently Added and Recently Released rows into one row per type, deduplicated and sorted by date.
- **A Playlist Order sort** for the playlist and collection rows, so a curated order is honored instead of being re-sorted alphabetically.
- **Duplicate titles collapse** when the same film sits on two servers or in two libraries, keeping the copy that has your watch progress.

</details>

## Playback and media control

- **Pre-playback track selection**, with your audio and subtitle picks remembered for that title and for the rest of a series.
- **Trickplay preview** thumbnails while scrubbing, loaded ahead so they're ready when you start to seek, and **media segment skipping** for intros and credits, with a Skip prompt that shows over the player controls too.
- **Pause While Scrubbing** (on by default, needs trickplay) pauses playback while you seek and carries on from the new spot when you press play. **Chapter Marks** (off by default) marks where each chapter starts on the seek bar. Both are under Settings > Playback > Player. Holding Left or Right speeds seeking up to 30, 60 and then 180 seconds a step. Channel Up and Down go to the next or previous episode, and jump between chapters on movies.
- **Hide Controls After** under Settings > Playback > Player keeps the controls up for 1, 3 or 5 seconds after your last press (5 by default), and **Dim Controls in HDR** dims them by up to 70% while HDR plays.
- **An episode browser in the player.** The Episodes button opens the season that's playing, with season tabs and anime markers, and plays the episode you pick from where you left off.
- **A playback queue.** When you play from a playlist, the **Playback queue** button shows what's coming up.
- **Next episode countdown** in the last seconds of an episode, a **still watching prompt**, **cinema mode pre-rolls** with an optional Skip button, and a **sleep timer**. The player controls also have a **Favorite** button, which favorites the channel during Live TV, and chapters show as a row of chapter cards with the server's chapter images.
- **Multi-part movies** play their parts one after another.
- **Theme music playback** for shows and movies, with volume control.
- **Subtitle downloads** and **in-app trailers** without leaving the app. Subtitle search results show the provider, rating, and download count, with badges for AI Translated, Machine Translated, SDH, Forced, and Perfect match, and **Subtitle Download Languages** searches up to five languages at once. Trailers play in up to 1080p and keep the original soundtrack instead of YouTube's automatic dubs, a title with more than one trailer gets a picker, and **Trailer Volume** sets how loud they play.
- **Quick Subtitle Toggle** (off by default) switches subtitles on and off when you press Up with the controls hidden, or press the remote's Subtitles button. **Subtitles on Short Rewind** (off by default) shows them when you go back 30 seconds or less, until playback catches up. Both are under Settings > Playback > Subtitles.
- **Original Language** as your **Default Audio Language** plays each title in the language it was made in.
- **Dual subtitles.** With **Secondary Subtitles** on, a second SRT or WebVTT track stacks above the first with its own size, offset and color.
- **Prefer text subtitles** and **Prefer external subtitles** rank SRT and VTT above picture subtitles, and files next to the video above embedded tracks.
- **A separate subtitle style for HDR**, since white subtitles read far brighter in HDR than in SDR.
- **A full subtitle color palette** of 15 colors for the text, text stroke, and background, in both the SDR and HDR styles. Transparent is offered for the stroke and background but not for the text.
- **More subtitle styling** under Settings > Playback > Subtitles > Subtitle Customization: **Text Stroke Width**, **Bold Text**, a **Text Shadow** with its own intensity, offset and blur, and a **Font** from 10 Google Fonts, downloaded the first time you pick one. The player's Subtitle Appearance has the same controls.
- **A subtitle offset strip** at the top of the screen that lays the cues out on a 10 second ruler while you adjust the offset of a text subtitle.
- **PGS subtitles on LG** in a direct played MKV are read straight from the file, so they don't wait for the server to extract them first.
- **Read embedded text subtitles from the file** on LG (off by default) shows SRT tracks inside an MKV without waiting for the server to extract them, even on servers that can't extract at all. It's under Settings > Playback > Subtitles > Subtitle Rendering.
- **Wait for ASS/SSA subtitles** on LG (off by default) holds the video until styled subtitles are ready, so the first lines show. It's under Settings > Playback > Subtitles while ASS/SSA Direct Play is on.
- **Transcode Audio Codecs** under Settings > Playback > Audio has the server convert the audio codecs you pick while the video plays untouched.
- **A Playback Information dialog** that says in plain words why a file is transcoding, how the audio is delivered, what was converted from what, and how many frames were dropped. It also says when a streaming limit on the server is the reason.
- **Live playback stats.** **Show Playback Stats** in Playback Information puts a small panel over the video with how much is buffered, the bitrate and how often it had to rebuffer, plus network activity on some converted streams. It's on every TV except Samsung, whose player doesn't report any of this.
- **Configurable time labels around the progress bar**, with six slots for elapsed time, total duration, time remaining, the current time, and a wall clock "Ends at".
- **The title logo during playback**, with the season and episode under it for shows.
- **Remote media keys** for play, pause, fast-forward, rewind, and stop.
- **Remote control from other Jellyfin apps**, covering play, pause, stop, seek, next, previous, the TV's volume and mute, messages, the d-pad, audio and subtitle tracks, repeat, shuffle, and Play Now, Play Next, and Add to Queue. A phone remote can open Search on the TV and type into it as you go.
- **SyncPlay** on Jellyfin, for watching together with people on other Jellyfin apps. While you're in a group, detail screens show a **Watch with group** button, and the SyncPlay dialog has **Watch now**. The SyncPlay screen shows the participants' avatars and the groups available, and backing out of a group's player opens the group's dialog again. Moonfin's own way to watch together is [Watch Parties](#watch-parties).
- **OLED burn-in protection** through a screensaver that starts after a set time in the menus or while playback is paused. Settings > Appearance > Screensaver picks the backdrop (Library Art, Black, Moonfin, Calm, Neon Pulse, or Aurora) and a component on top of it (Moonfin Logo, Clock, Runner, or None), with its movement from Static to Ultra, its size from Thumbnail to Large, and one of nine positions when it's static. Library Art can be limited by content type, libraries, collections, and excluded genres. A live preview shows each change, and the settings sync through Moonbase. **Show During Music and Audiobooks** lets it start while audio plays, and on LG and Samsung **Let TV Sleep After** closes Moonfin after 15 minutes to 2 hours without a button press, so the TV's own screensaver and sleep take over. Anything paused is stopped first, so it keeps its resume point.
- **A clock offset setting** from -12 to +12 hours for TVs that report the wrong time.

## Watch Parties

Watch a movie or episode with other people on your server, each on their own device, with everyone kept in step. The rooms are hosted by the Moonbase plugin, 3.1.0 or newer, on Jellyfin and Emby, and by Moonbase for Plex. Silo has a Watch Party of its own. The server side is on [Watch Parties](https://github.com/Moonfin-Client/Plugin/wiki/Watch-Parties) on the plugin wiki.

- **A Watch Parties screen**, from the **Watch Parties** button in the navigation bar or Settings > Playback > Watch Parties, with **Start a watch party**, **Join with a code** (it takes an invite link too), and a tile for each party you can watch. On Jellyfin, SyncPlay groups show there as well, each labeled.
- **A Watch Parties row** leads Home while parties are running, ending with a **Start a watch party** card.
- **A lobby** with the room code, a QR code that gets the invite link onto your phone, everyone shown as Ready or Joining, and a vote on what to watch. The host picks a title with **Watch with group** on its page, where a series or season stands for its next episode.
- **A shared start** that waits for everyone's player, 10 seconds at most, then counts down 3, 2, 1.
- **In the player**, notes name whoever paused, resumed or skipped, the last three chat messages show over the video for a few seconds, and reactions float up. **Chat** in the player controls has six reactions, quick replies and **Type**, and **Your watch party** lists everyone's status.
- **Host controls**: **Make host**, **Remove**, **Everyone can control playback**, **Room PIN** and **End for everyone**.
- **Party alerts**, off by default, show a banner when someone on your server starts a party you can watch. It never takes focus.
- You only see, and can only join, parties for something you're allowed to play.
- On Jellyfin, **Start parties with** picks whether you start a watch party or a SyncPlay group. Without the Moonbase plugin, Jellyfin uses SyncPlay alone, and Emby and Plex have no watch parties.
- **On Silo**, Watch Parties opens Silo's own rooms, with no Moonbase needed. Start one or join with a code, and the host can resume where anyone left off. **Room settings** let guests play and pause and let everyone vote on movies, and with Moonbase for Silo, **Subtitles for everyone** picks the subtitles for the room. The room plays the version the host picked.

## Live TV and recordings

- **An Electronic Program Guide** with a hero band that shows the focused program's artwork, genre tinted cells, ended programs faded out, and episode titles with their numbering. It has a filter rail for movies, series, sports, news, kids, premieres, and favorites, channel sorting that's saved and synced, a date picker, and Now, Earlier, and Later controls. Fast-forward and rewind page through the channel rows, and so does holding Up or Down.
- **The guide opens on the channel you last watched**, and Back returns there first, then moves up to the filters, and leaves the guide from there.
- **Remote buttons on Samsung.** Guide opens the guide, and Caption, MTS and Record open the subtitle, audio and record choices. Channel List opens Recordings, since Samsung remotes have no Recordings button.
- **A quick channel changer** during live playback. Press Up, or the Channels button in the player, for a carousel of channels in guide order that wraps around at both ends. If a channel fails to tune, the one you were watching comes back, and the carousel closes after 2 minutes without a key press.
- **Rewind live TV.** Once a stream holds at least a minute, the seek bar runs from the start of that window to live, and **Jump to Live** takes you back. Live TS streams on Samsung can't rewind.
- **A Live TV button** in the top bar or sidebar when the server has Live TV. **Show Live TV Button** under Settings > Appearance > Navigation Bar is on by default, and Live TV leaves the Libraries list while the button is showing.
- **DVR recordings** browsing and playback with a single button press.
- **My Recordings** keeps the recordings you scheduled apart from everyone else's, with **Everyone** and **Mine** to switch between them. When someone else is recording the same thing, Moonfin says so before you cancel or delete it. It needs the Moonbase plugin.
- **Watch from the start.** Pick a channel in the guide while its program is being recorded, and Moonfin asks whether to watch live or from the start.
- **Recording from the player and the guide.** The player's Record button records the program, the episode or the series, with series choices for all episodes, new episodes only or episodes not already recorded, and a program that already started can also record a later showing. Series recordings get their own mark in the guide.
- **Incomplete recordings** that missed part of their program get a badge with how many minutes were recorded, and Live TV managers can Keep as Complete. It needs the Moonbase plugin.

## Retro games

- **Game library, details, and player** built on EmulatorJS and backed by the Moonbase server plugin. The details screen shows the snapshot, the developer, publisher, region and size, a save line with Start fresh, and the core picker next to Play.
- Needs webOS 5 or Tizen 5 and newer, since the emulator runs on WebAssembly.
- **Save states and battery saves sync through the server**, so you can pick a game back up on another device.
- **RomM account linking** under Settings > Integrations > RomM, when the plugin is set up with RomM. Approve the code on your phone, then play your own RomM games with your saves going to RomM.
- Box art comes from the server's Games thumbnail endpoint and keeps its own shape in the grid, and Fast Forward, Rewind, Page Up and Page Down page through the grid.
- **Game library rows on Home.** A game library's Recently Added and Recently Released rows show each game's box art in its own shape, a clean name, a description and an in-game backdrop, and a card opens the game. They need Moonbase 3.1.1.
- Moonfin provides no games or BIOS files. They come from a library you assemble on your own server. The full disclaimer is on the plugin's [Retro Games](https://github.com/Moonfin-Client/Plugin/wiki/Retro-Games) page.

## Achievement Badges

- Shows up under Settings > Integrations > **Achievement Badges** when the Jellyfin server runs the third-party Achievement Badges plugin. It isn't available on Emby, and Moonbase isn't needed for it.
- Your rank, score, and a showcase of badges, with badge pages that show your progress and suggest titles to watch.
- Daily and weekly quests with one reroll each, power-ups, a shop, stats, a leaderboard, and an activity feed.
- Avatars and rank titles to change how your profile looks.

## Details screen

- **Ten detail screen styles** under Settings > Appearance > Details Page > **Details Screen Style**, all of them offered in the setup wizard. Frost is the default, and a TV that never picked a style moves to it. Modern is a cinematic layout with Read More collapsible descriptions and focusable tabs. Classic is the original layout with everything centered in one stack. Person pages open in the style you pick, except that Stage, Premiere, Frost and Quick Look open people and albums in Modern, and Minimalist opens them in Spotlight. Nouveau opens albums, artists and books in Modern. Playlists open in Modern unless you picked Classic or Marquee.
- **Spotlight** puts the artwork first, with Play and a few actions up front and the rest under More Actions. A band of summary cards with counts, for things like seasons and episodes, cast, crew and studios, chapters and extras, More Like This, collections, and the file details, opens each one as a pop-up grid. Extras are sorted into Behind the Scenes, Deleted Scenes, Featurettes, Interviews, Scenes, and Shorts, and a version badge shows next to the title when there's more than one version.
- **Nouveau** scrolls the whole screen as one page, with every section stacked as a row. It opens on the season you're up to, selecting an episode's artwork plays it, a rail shows each collection a movie or show is in, and a footer holds the studios, the Seerr details, and the file information.
- **Minimalist** is the artwork, one row of buttons, and the episodes with season tabs, plus an Extras button on movies. It covers movies, series, seasons, episodes, videos and collections. Playlists open in Modern, and anything else opens in Spotlight.
- **Stage** puts the poster on the left with the buttons under it, and the title, ratings, tracks and episodes beside it.
- **Premiere** centers the title over a full screen backdrop, with the buttons and ratings under it and framed sections further down.
- **Quick Look** opens a drawer down the right of the screen you were on, and **Open full page** opens the title in Modern.
- **Frost** puts the title in a glass window over its blurred art, with a toolbar of buttons and a bar of tabs. It follows your theme's colors, and its Details tab shows the file name.
- **Marquee** puts lit tabs over the title and a ticket to play, with each part of the page behind its own tab. It has its own pages for people, albums, artists, books and playlists too.
- **Changing backdrops.** When a title has more than one backdrop, the page moves through them. **Backdrop Duration** under Details Page is 5 to 30 seconds (15 by default), and **Shuffle Backdrops** mixes the order. Frost and Quick Look keep one backdrop, and so do Plex servers.
- **Show Full Date** and **Show Original Title** under Details Page show the whole release date instead of the year, and a title's original name.
- **A Server button** shows when the same title is on more than one of your servers, and switches to another server's copy.
- **Season pages** open from the season tabs in every style.
- **Sections** under Details Page hides the parts of the details screen you don't want, from the version badge to Reviews and Streaming services.
- **Reviews** from TMDB through Moonbase, as cards you open to read in full.
- **File Information** in Modern's Details tab shows the file size, the date added, the audio and subtitle tracks, and a direct play check that explains in plain words why a file won't direct play, with hints.
- **Action Buttons on Screen** sets how many buttons stay on the screen before the rest move into More Actions. Choose Auto (Theme Default), 1 (Play only), any number from 2 to 10, or All (Horizontal Scroll).
- **Metadata Row**, under Details Page, shows, hides, and reorders Release Year, Parental Rating, Runtime & Seasons, Series Status, Upcoming Episodes, Genres, and Seerr Availability, and it syncs through Moonbase. Upcoming Episodes shows the next air date from Sonarr through Moonbase, with TMDB as the fallback.
- **Anime markers** from Moonbase (Filler, Mixed Canon/Filler, Recap, Manga Canon, Anime Canon, and Subbed, Dubbed, or Subbed/Dubbed, or the short Sub, Dub and Sub/Dub) on episode, season, and movie cards, on detail screens, and on the player's Next Up card and episode browser. There's no toggle in the app. The server admin turns them on in Moonbase.
- **Recommendation System** picks where More Like This comes from, with up to 20 titles: Moonfin Recommends, Server Recommends, TMDb Similarity, or Hybrid.
- **Collections play as a queue**, starting from the film you're part way through or the first one you haven't watched, and they get a Shuffle button. Modern, Spotlight, Nouveau and Marquee show the collection as a playlist sorted by Server Order, Release Order, Alphabetical or a Custom Order you arrange with Move Up and Move Down. In Stage, Premiere, Frost, Quick Look and Minimalist a collection shows the cast and crew of its titles, a title's menu on its page has **Remove from Collection**, and the titles load 50 at a time.
- Metadata organized into clear sections for genres, directors, writers, studios, and runtime, with taglines above the description and circular cast photos.
- **Playlist management** to add an item to a playlist or create a new one, reorder, and remove. Playlists can be sorted and filtered without changing them on the server.
- **Add to Collection**, an **artwork selector**, and an admin Identify option.
- **Chapters, collections, media versions and multi-part movies**, so you can jump to a chapter, see which collections a title belongs to, pick between versions by their length and file size, and see a movie's other parts under Additional Parts.
- **Extras and special features** such as behind-the-scenes clips and trailers, when the server has them, listed in order. Show pages include the extras from their season folders.
- **Person pages** with Movies, Series, Guest Appearances, and Music Videos, plus Crew Contributions and Appearances from Seerr, with each role under its title. **Display** sorts the credits by title or release date and can group repeated roles. People who are only on Seerr open on the same screen.
- **Ratings** from Rotten Tomatoes and the community, plus **your own rating** as a like and dislike, out of five stars, or a score out of ten. On Jellyfin and Emby, **Rating Intervals** under Details Page adds half and quarter steps.
- **Spoiler-free browsing** with toggles to hide descriptions on the home screen and on movie, show, season, episode or collection pages, and to use series artwork in place of episode stills.

## Kids Mode and blocked ratings

Both are under Settings > Account.

- **Kids Mode** gives a child a simpler app and locks the way out with a new 4-digit PIN each time you turn it on. It's off by default, stays on that TV instead of syncing, and your own layout comes back when you exit.
  - **Its own Home** has big buttons for **My Shows**, **My Movies** and **My Games**, one big Keep watching card, the newest movies and the shows they watch most. My Games only shows when they have a game library.
  - **Finding things without typing.** My Shows and My Movies have **Say it**, for the TV's own voice input, and **Spell it**, a letter pad where any word in a name can match.
  - **Simple show and movie pages** with one big Play button, Favorite, Surprise me on shows, and every episode as a big numbered picture.
  - **A player with big buttons**, a star on the progress bar, a **Words on screen** switch for subtitles and an Up next card.
  - **Ask a grown-up.** When a Moonbase admin has picked grown-ups, the child can ask them to turn Kids Mode off, and they answer from their own device.
  - **What's left out:** Settings shrinks to leaving Kids Mode. Libraries, Live TV, Seerr, the Calendar and Watch Parties leave the navigation, and search leaves Seerr out.
  - A Moonbase admin can also pick which shows, movies and games show up. With none picked, it's everything the account can see.
- **Blocked Ratings**, under **Parental Controls**, apply everywhere: home, search, suggestions, favorites, libraries, genres, people, detail screens, and playback, including SyncPlay and the next episode. A blocked title shows a padlock and "This isn't available", and it won't play. Blocking a rating also blocks everything stronger than it, and ratings that can't be ranked are listed under Only blocks itself. Episodes without a rating use the series rating. Unrated titles still show, except in the media bar, which leaves them out once you've blocked a rating. Blocked ratings are kept per server and per user, and they don't sync.
- **A sign-in PIN for each account** under **PIN Code**. With the Moonbase plugin the PIN is kept on the server, so it's the same on every device, and the TV's copy is the fallback when the server can't be reached. **Forgot PIN?** clears it once you sign in again with your password or Quick Connect.
- **Wrong PINs lock you out for a while.** After five wrong tries at the Kids Mode PIN or the sign-in PIN, each new try waits longer, up to 15 minutes.

## UI and theming

- **Built with SolidTV**, SolidJS on a fork of the LightningJS renderer, drawing every screen into one WebGL canvas with focus handling made for remote and D-pad navigation. UI text is Roboto, as on Moonfin-Core, with the theme's own faces where a theme sets them.
- **Settings laid out like Moonfin-Core's**, under Account, General, Appearance, Playback, Storage, Integrations and About, so a setting sits in the same place on every client. Settings opens full screen with the categories in a pill across the top, and a live preview beside it shows the screen the focused setting changes: Home, the details page, the player, search, the calendar or a library. Press Right to switch scenes, and picker choices show in the preview before they're saved. **Settings Sync** under Account picks which Moonbase profile this TV syncs with.
- **A setup wizard on first run** covering navigation position, the style of the top bar or sidebar, media bar style, home rows style, and detail screen style, each with a live preview built from your own library artwork, and ending with a theme pick and your audio and subtitle languages. When the server doesn't have Moonbase, that last step explains what it adds, and Jellyfin admins can install it and restart the server right there. It skips anything already decided, is fully skippable, and can be replayed from Settings.
- **Themes**, from four built-in looks to community and server themes. See [Themes](#themes) below.
- **Media bar styles** with six options (Moonfin, MakD, Gallery, Banner, Bookshelf, and Aya), each with auto-advance and smooth transitions. Aya is a rounded hero frame that floats in the page and keeps the backdrop alive behind it. MakD follows MakD's v6 Classic layout with Info, Play and Favorite buttons, and Banner matches Moonfin-Core's size and placement. The media bar can draw from libraries, collections and external lists, and pressing Home while you're on Home brings up fresh titles. **Sort Order** picks the order its titles come in, and **Followed Series First** puts series you've started or marked as a favorite first. **Trailer Preview** (off by default) plays a title's trailer in it after 3 seconds.
- **The media bar's Source** under Settings > Appearance > Home Screen > Media Bar is Random, Recently Added, Recently Released or New Releases, which takes in new series, seasons, episodes and movies. Under New Releases, **Labels** picks which of those the **New Release Banner** flags, **Show Tagline** adds a new movie's tagline, and **New Episode Window** and **New Movie Window** set how long a title counts as new.
- **Button customization** for the details row and player controls, synced through the server.
- **Settings search** to jump straight to the setting you're after.
- **Accent color customization**, **UI scale** for your viewing distance, **backdrop blur settings**, and **watched and favorite badges** right on the cards.
- Item details appear in the row, so you don't have to open every title to see what it is.
- **Seasonal effects** for Christmas, Halloween, Valentine's Day, Easter, Pride, Lunar New Year, Diwali and more, with a density setting and a **Focus Follower** on Home for each holiday, like Cupid's arrow or Santa's sleigh.
- **Loading animations** under Settings > Appearance > Loading Animation, with a live preview. Pick the image (Moonfin Logo, Spinner, Runner, Moon Phases, Moonfin Phases, Neonfin Phases, or None), its size, one of nine positions or Bouncing, its speed, and whether it shows text. The settings sync through Moonbase.
- **Skeleton placeholders** on Home, libraries, music, and the detail screen, so a screen shows its shape while it loads.
- **Messages from your server admin** through the Moonbase plugin. Turn on **Show Messages Button** under Settings > Appearance > Navigation Bar (off by default) for a Messages list with an unread count, Mark all as read, and links shown as a QR code. Popup messages open by themselves, but never during playback, and messages you've received stay readable offline. It needs a Moonbase version that supports messages.
- **Notifications from your server** through the Moonbase plugin, under Settings > Integrations > Notifications. **New Media Added** tells you when something new lands in your libraries, with whether new episodes cover every show or only the ones you watch and which libraries count, and **Recordings** tells you when a recording you scheduled finishes or fails. With Seerr, the request and issue switches are there too. Alerts show as a banner while Moonfin is open, **Notification History** lists the recent ones and opens what each was about, and **Send Test Notification** checks that they arrive. An older Moonbase shows only New Media Added and the Seerr switches.
- **A diagnostics log viewer** that can send reports to Moonbase on your server, on every server type, when Moonbase has client log upload turned on.

## Themes

- **Four built-in looks**: Moonfin, Neon Pulse, Glass, and 8-bit Hero, under Settings > Appearance > App Theme. Glass is a dark frosted look. The app can't blur what's behind it on a TV, so it draws a light frosted fill and a hairline instead. Picking a built-in also sets **Focus Border Color** to that theme's own color, and picking any other theme sets it to Theme Default, which follows the theme.
- **Community themes** from the **Theme Store** under Settings > Appearance, which shows each theme's main colors before you save it. Themes your server admin uploads to Moonbase show up in App Theme by themselves, and the TV checks for new or changed ones when you sign in, when settings sync, and when you come back to the app. With settings sync on, a Jellyfin server also tells the TV as soon as one changes.
- **Preview** on a theme card draws that theme without saving it. **Keep** picks it, and **Revert** or Back puts yours back. In the Theme Store, Preview is on the themes you haven't saved yet.
- **Themes with their own layout** ask before they change yours, and list the settings they'd change. **Use its layout** changes them, and **Restore my previous layout** at the top of App Theme puts back what they replaced. The layout settings sync to your other TVs like any other setting, and only a theme you pick yourself ever asks.
- **What Smart-TV draws from a theme**: accent titles, edge glow, text glow, outlined panels on the Classic, Stage and Premiere details pages and on theme layouts, the pixel look's square corners, the glass look without blur, all five theme fonts, nav surfaces, card focus size and glow, and the theme's scrim color on most details pages. It skips the bottom navbar settings. The sidebar drawer, Tabline, Reel and Mosaic keep their own fill. A translucent nav surface makes it more see-through, and a glass one lightens it a little. The full list is under [What each app draws](https://github.com/Moonfin-Client/Plugin/wiki/Themes#what-each-app-draws) in the Plugin wiki.
- **Screen layouts**: a theme can lay out the details page, a person's page and Home's media bar piece by piece, including in the style of the Moonfin, MakD, Aya or Banner bar. **Use the Theme's Layout**, under Details Screen Style and Media Bar Style while the theme has a layout for that screen, turns them on, and saying yes to the theme's layout turns it on for you.
- Your theme choice syncs through Moonbase, and a theme the TV can't find never clears it. To build and share your own, see [Themes](https://github.com/Moonfin-Client/Plugin/wiki/Themes) and [Theme Authoring](https://github.com/Moonfin-Client/Plugin/wiki/Theme-Authoring) in the Plugin wiki.

## Privacy

- Settings > About > **Privacy Policy** shows a QR code for [moonfin.io/privacy](https://moonfin.io/privacy), the policy for every Moonfin app and the server plugin.
- Trailer lookups on SponsorBlock send only a short prefix of the video's hash, so SponsorBlock can't tell which trailer is playing.
- Diagnostic logs blank out passwords, secrets, tokens and email addresses along with server addresses. See [Collecting Logs](Collecting-Logs#what-is-in-the-report).
- **Allow Self-Signed Certificates** never applies to plex.tv or Emby Connect, since those calls carry your password or token.
- Posters from TMDB load over HTTPS. LG TVs older than webOS 5 and Samsung TVs on Tizen 3 and older start on HTTP and switch to HTTPS once a poster loads over it.

## After Hours

- Press OK on **Version** under Settings > About seven times to unlock After Hours, five small games made from Moonfin itself: Buffer Run, Fast Forward, Cable Crawl, Case Stack and Pixel Purge.
- Each game keeps a top 3 for the server with Moonbase 3.1.0, or for the TV otherwise.

## Updates

- **In-app updates on Samsung and LG.** When a new version is out, the panel offers **Download Update**, shows the progress, then **Restart to Update**, and Moonfin opens again on the new version with everything kept. Updates bring new translations with them, and they're signed and checked on the TV before they're used. Close the panel to stay on your version, and Settings > About > **Check for Updates** brings it back. Going from 3.1.1 or older to 3.2.0 takes one install by hand, see [Installation and Sideloading](Installation-and-Sideloading).
- **Keep Developer Mode Active** under Settings > Account (LG, on by default) renews the TV's Developer Mode session every time Moonfin opens, so the TV doesn't remove the app when the timer runs out.

## Performance

- **Automatic performance tuning** detects how capable your TV is and dials the heaviest visual effects up or down, so older sets stay responsive while newer ones keep the full look.
- **Performance** under Settings > General lets you choose the tradeoff yourself: Auto, High Quality, Balanced, or Performance.
- **Smooth Scrolling** under Settings > General > Performance glides rows and library grids to the focused card, and Home rows keep the focused card at the left edge. It's on by default only on TVs fast enough for it, or when Performance is set to High Quality, since gliding costs slower TVs more frames than it saves. It's kept on the TV rather than synced. Card art decodes off the main thread, so a poster arriving mid-scroll doesn't stall it.
- **Background blur is drawn by your server.** Jellyfin and Emby send the artwork already blurred and smaller, so every TV gets the blur you picked without the cost of drawing it.
- Library grids reuse their tiles and move their own focus, so a held arrow stays smooth, and the details screen's shading is a small stretched image instead of full screen gradients.
