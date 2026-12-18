# User Guide

How to use Moonfin on the TV day to day: the remote inside the player, typing, finding things, and making the app look the way you want. For the first-time setup see [Getting Started](Getting-Started).

Every setting mentioned here can also be found by typing its name into the search box at the top of Settings. While you move through Settings, a preview beside the list shows the screen the focused setting changes, and Right switches between its scenes.

## The player with the remote

| Button | What happens |
|---|---|
| Left / Right | Seek back or forward by the **Seek Step** (10 seconds by default) and show the controls. Keep pressing to jump further before it applies. Hold it and the jumps grow to 30, 60 and then 180 seconds |
| Up / Down | Show the controls and move between the rows of buttons. Up from the progress bar reaches a Skip prompt. With **Quick Subtitle Toggle** on, Up switches subtitles on and off while the controls are hidden. During Live TV, Up opens the channel changer |
| OK | Play or pause when the controls are hidden, and on the progress bar too. When a Skip Intro, Skip Credits or Next Episode prompt is on screen, OK takes it |
| Play / Pause | Play or pause |
| Rewind / Fast forward | Jump back by **Skip Back Length** (10 seconds) or forward by **Skip Forward Length** (30 seconds) |
| Channel Up / Down | Go to the next or previous episode. On a movie they jump between chapters, in music they skip tracks, and during Live TV they change channels |
| Stop | Leave the player |
| Back | Close whatever is open first (a Skip prompt, a menu, the controls), then leave the player |

All three lengths are under Settings > Playback > **Player**, along with **Hide Controls After**, which keeps the controls up for 1, 3 or 5 seconds after your last press, and **Dim Controls in HDR**, which dims them while HDR plays. During Live TV, Left and Right seek inside what the stream holds once it can rewind (see [Live TV](#live-tv)), and only show the controls otherwise.

On LG, clicking the picture with the Magic Remote plays or pauses and brings up the controls.

While you scrub with Left and Right, playback pauses so you can look through the preview thumbnails, and Play or OK carries on from the new spot. That's **Pause While Scrubbing**, on by default under the same screen's Trick Play section. It needs **Trick Play** on and a video with preview thumbnails, and it stays out of the way during SyncPlay. Turn it off to keep playing and jump as soon as you stop pressing. **Chapter Marks**, also there and off by default, marks where each chapter starts on the progress bar.

There is deliberately **no playback speed control**. These TVs hand the playback rate to a native pipeline that can't stretch audio and drops it instead, so every speed other than 1x played silent.

### Choosing the audio language or subtitles

- On a movie or episode page, pick the **audio** and **subtitle** track before pressing Play. Moonfin remembers the choice for that title, and for the rest of a series on an episode, and matches it by what the track is rather than its position, so it survives a reorder.
- Inside the player, the controls have Audio and Subtitles buttons for switching mid-film. A **Fetching subtitles** note shows while a subtitle you picked is still loading.
- Subtitles out of step with the speech? The Subtitles button has **Offset**, which moves them earlier or later a tenth of a second at a time in a small strip at the top of the screen. For text and ASS subtitles it also shows the lines around the current moment on a 10 second ruler, so you can watch them slide into place as you adjust.
- On a Silo server, **Sync to audio** in the Subtitles menu has the server listen to the audio and line the subtitles up for you. It can take a few minutes on a long video.
- Missed a line? Turn on **Subtitles on Short Rewind** under Playback > Subtitles, and going back 30 seconds or less shows subtitles until playback catches up.
- **Quick Subtitle Toggle**, on the same screen, lets Up or the remote's Subtitles button switch subtitles on and off while the controls are hidden.
- **Two subtitles at once:** turn on **Secondary Subtitles** under Playback > Subtitles, and the Subtitles button asks whether you're picking the primary or the secondary track. A second SRT or WebVTT track stacks above the first, with its own size, offset and color. **Preferred Secondary Subtitle Language** puts a language first in that list.
- Defaults live under Playback > **Audio** (default and fallback audio language, prefer audio description) and Playback > **Subtitles** (when subtitles load automatically, default and fallback language, prefer SDH, prefer text or external subtitles). **Original Language** as the default audio language plays each title in the language it was made in.
- Size, position, colors, background, text stroke, bold text, a text shadow and the font are under Playback > Subtitles > **Subtitle Customization**, and the player's Subtitle Appearance has the same controls. **Font** offers 10 Google Fonts, downloaded the first time you pick one. **Separate HDR Style** holds a different style for HDR films, because white text reads far brighter in HDR.
- No good subtitle? The Subtitles button can search for one when the server has the OpenSubtitles plugin. **Subtitle Download Languages** under Playback > Subtitles searches up to five languages at once.

### Skipping intros, what plays next, and falling asleep

Under Playback > **Skipping & Autoplay**:

- **Intro Segments** and **Outro Segments**: ask, skip on their own, or do nothing. The Skip prompt shows over the player controls too, and comes back with the controls until the segment ends. **Auto Hide Skip Button** takes the button off the screen after a while.
- **Autoplay Next Episode**, the **Next Up Display** and its countdown style, **Next Up Timeout**, and the **Still Watching Prompt**. The Next Up card shows for the last Next Up Timeout seconds, and the next episode starts when the file ends.
- **Cinema Mode** plays trailers or pre-rolls before a film, and optionally before episodes. **Cinema Mode Skip Button** shows a Skip button for the first ten seconds of each pre-roll.

The player's own controls include a **Sleep timer**, a **Favorite** button (on Live TV it favorites the channel), chapters as a row of chapter cards, and on a show an **Episodes** button that opens the season that's playing so you can pick another episode. Playing from a playlist adds a **Playback queue** button that shows what's coming up. **Playback Information** has **Show Playback Stats**, a small panel over the video with the buffer and bitrate, plus network activity on some converted streams (not on Samsung). Under Playback > Player, **Show Description on Pause** dims the video and shows up to 8 lines of the overview as soon as you pause, **Trick Play** shows preview thumbnails while seeking, and **Player Zoom Mode** fits the picture or fills the screen with **Zoom to Fill**.

### Rearranging the player and the details page

Playback > Player > **Player Buttons** picks which buttons the player shows. **Progress Bar Time** sets what the six slots around the progress bar display: elapsed, remaining, total, the clock time the film ends at, the current time, or nothing. Appearance > Details Page > **Action Buttons** does the same for the details page, and **Action Buttons on Screen** sets how many stay in the row before the rest move under More Actions. With the Moonbase plugin these layouts follow you to other devices.

## Typing on a TV

The keyboard that opens for text fields comes in four styles under Settings > General > **Keyboard Style**: **Docked** (the default) fills the bottom of the screen and shows what you type above the keys, **Glass** is a frosted panel with larger keys, **Classic** is the original Moonfin keyboard, and **Native** hands over to the TV's own keyboard, which is where voice input lives. A key on the keyboard switches style too. Each one has more than the letter grid:

- **Layouts** follow the app language: QWERTY, AZERTY for French, QWERTZ for German and several Central European languages.
- **Symbol and number pages**, and a phone-style pad for PINs and ports.
- **Hold OK** on a letter for accented versions.
- **A movable cursor** to fix a typo in the middle of a word, and a **paste key** for addresses and passwords copied on your phone.
- **Suggestions** above the keys offer recent servers, usernames and searches. Passwords never show suggestions.
- **Show password**, a chip above the keys in a password field, shows or hides what you've typed.
- On Xbox, Y types a space, the bumpers move the cursor, the left stick is Shift, the left trigger switches between letters and numbers, and the right stick moves through the suggestions.

## Quick actions on a card

Hold OK on a movie, show, season, episode, song, album or collection card for a menu of things you can do without opening it:

- **Play** or **Resume**, **Restart** on something you've started, and **Mark as Watched** or **Mark as Unwatched**.
- **Hide from Continue Watching** on something you've started, and **Hide from Next Up** on an episode.
- **Add to Favorites** or **Remove from Favorites**, **Add to Collection** (when your account can manage collections) and **Add to Playlist**, with **Remove from Collection** and **Remove from Playlist** under them whenever the item is in one.
- **Go to Season** and **Go to Series** on an episode.
- Admins on a Jellyfin server also get **Refresh Metadata**, **Identify** and **Change Artwork**, and so do Silo admins on movies, shows, seasons and episodes.

## Finding things

- **Search** groups results into tabs by type, offers your last ten searches as chips, and includes Seerr results and games when those are set up. When the server admin turns on smart search in Moonbase, two or more words describing what you want put **Smart Search** rows first, with a second row for titles you don't have through Seerr.
- **Genres** browses everything by genre in one place. **Surprise Me** asks a few quick questions, like movie or show, how much time you have and which genre, and picks something for you. Leave a question open if you don't mind, and **Not this one** moves on to another pick. Both buttons can be shown or hidden under Appearance > Navigation Bar, where **Show Libraries Individually** also gives each library its own button.
- Inside a library, **Sort & Filter** only lists what that library actually holds, and the filters and sort you pick stay with that library. **Group By** splits a movie or TV library by decade, genre, parental rating or studio.
- **Show Alphabet** in Sort & Filter adds a letter bar, and picking a letter jumps to the first title under it.
- **Folder View** lists a library one folder at a time, with breadcrumbs. It's in the library's Sort & Filter, right under Show Alphabet, and Home Videos and libraries with no type start in it.
- **Display** in a library picks the scroll direction, Poster, Thumbnail or Banner cards, and the poster size. **Titles Under Posters** is under Appearance > Libraries.
- **Video Library Style**, **Music Library Style** and **Book Library Style** under Appearance > Libraries change how those libraries are laid out.
- A book series opens its own page with its books listed, and a book in a series offers **Go to Series**. Turn on **Treat Book Folders as Series** under Appearance > Libraries if your series are folders.
- OK on a photo shows a **Slideshow** button. Videos in the folder play in full during it, and **Slideshow Interval**, **Play Videos in Slideshow** and **Video Sound in Slideshow** are under Appearance > Libraries > Photos.
- With the LG Magic Remote, resting the pointer near the edge of a row or page scrolls it.
- **Live TV** has a program guide with a filter rail (movies, sports, kids and so on), a date picker, and recording straight from the guide. Recordings have their own view. More on it under [Live TV](#live-tv) below.

## Live TV

When your server has Live TV, a **Live TV** button sits in the navigation bar, and Live TV leaves the Libraries list while the button is there. Appearance > Navigation Bar > **Show Live TV Button** turns it off.

- **The guide** opens on the channel you watched last. A band at the top shows the focused program with its artwork, cells are tinted by genre, programs that already ended are faded, and episodes show their title and number.
- The bar above the grid has **Earlier**, **Now** and **Later** to move through the day, **Sort By** (Channel Number, Name or Favorites First, remembered and synced through Moonbase), **Select date**, and **Recordings**. The filter rail narrows the guide to movies, series, sports, news, kids, premieres or favorite channels.
- **Fast forward** and **Rewind**, or holding Up or Down, page through the channel rows. If you've wandered off, Back first takes you back to your last channel at the current time, the next Back moves up to the filters, and Back from there leaves the guide.
- On Samsung, the remote's **Guide** button opens the guide, **Caption**, **MTS** and **Record** open the subtitle, audio and record choices, and **Channel List** opens Recordings.
- Select a program to watch it, record it or the whole series, or favorite its channel. A series recording has its own mark in the guide, grayed out on showings the rule skips.
- **Skip TV Guide** under Playback > Quality & Decoding opens the first channel straight away instead of the guide.

### Rewinding and recording while you watch

- **Rewind:** once a channel's stream holds at least a minute, the progress bar runs from the start of that window to live and shows how far behind live you are. Left and Right seek inside it, and **Jump to Live** in the player takes you back. A live TS stream on Samsung can't rewind.
- **Record:** the player's **Record** button records the program, the episode or the whole series, and **Series Settings** picks all episodes, new episodes only or episodes not already recorded. For a program that has already started, it offers to record what's left now, a later showing, or both.
- **Watch from the start:** pick a channel in the guide while its program is being recorded, and Moonfin asks whether to watch live or from the start.
- **My Recordings**, with the Moonbase plugin, keeps the recordings you scheduled apart from everyone else's. **Everyone** and **Mine** in Recordings switch between them, and Moonfin tells you when someone else is recording the same thing before you cancel or delete it.
- A recording that missed part of its program shows **Incomplete** with how many minutes were recorded. Live TV managers can choose **Keep as Complete** on its page.

### Changing channels while you watch

Press **Up** during live playback, or the **Channels** button in the player, to open the channel changer. It's a strip of channels in guide order that wraps around at the ends. Left and Right move along it (hold to keep going), OK tunes, and Down or Back closes it. If a channel doesn't start, the one you were watching plays again. The strip closes by itself after two minutes without a press.

## Requesting movies and shows you don't have (Seerr)

When your server has Seerr connected through the Moonbase plugin and you've signed in under Integrations > Seerr, titles you don't own open the same details page with a **Request** button (and 4K when offered), a status badge, live download progress, and the streaming services that carry the title in your region. Requesting opens one sheet with Request and Request 4K, the seasons to pick, and how many requests you have left. The Requests view shows your requests as a poster grid you can filter by status, with the type, who asked and when, and a download bar while a title is on its way. A stuck download says why, like Stalled, Queued or Import blocked. **Settings > Integrations > Notifications** picks which Seerr alerts you get, and Favorites has a **Watchlist** tab. On Plex, Seerr works through Moonbase for Plex and signs in with your Plex account. On Silo, the request screens use Silo's own requests and no Seerr is needed. Setup steps are on [Seerr Setup](Seerr-Setup).

## The calendar

When your server has Sonarr and Radarr connected through Moonbase 3.1.0 with Seerr set up, or through Moonbase for Plex, a **Calendar** button sits next to Seerr in the navigation, and the **See All** card at the end of the Upcoming rows opens it too. It opens in the style picked under Settings > Integrations > **Calendar** > **Calendar style**.

In **Agenda**, the tabs at the top switch between **Upcoming** and **Recently aired**, and the right half of the screen previews whatever you're on, with **Play** when it's on the server, **Go to Series** or **Movie details**, and **Request** for titles you don't have. Press Right to reach those buttons and Left to go back to the list. OK on a row opens it, or plays it if **Selecting an item** is set to **Play when in library**. **Full calendar**, at the right end of the tabs, shows the whole month. Move to a day to see what's on it, and press OK on a day with entries to move into them. Moving onto one of the grayed days from the month before or after switches to that month.

Everything else, like which entries show, **Spoiler safe**, **My shows** and the first day of the week, is under Settings > Integrations > **Calendar**, and it syncs to your other TVs. **Show Calendar Button** is under Settings > Appearance > Navigation Bar. The **See All card** is under Settings > Appearance > Home Screen > Upcoming Calendars, and **Next air date at the end** is under Settings > Playback > Skipping & Autoplay. **Date Format** under Settings > General > Clock shows dates as Locale Default, Month / Day or Day / Month.

## Retro games

With the Moonbase plugin and a game library on the server, a Games entry appears with box art, and games play right on the TV with save states and battery saves synced through the server. If the plugin is set up with RomM, Settings > Integrations > RomM > **Link Account** shows a code to approve on your phone, and then you play your own RomM games with your saves going to RomM. It needs webOS 5 or Tizen 5 and newer. Setup and supported systems are on the plugin's [Retro Games](https://github.com/Moonfin-Client/Plugin/wiki/Retro-Games) page.

Moonfin provides no games or BIOS files. They come from a library you assemble on your own server, and you are responsible for holding the rights to anything you put there.

## Making the app look the way you want

Everything below is under Settings > **Appearance**, unless it says otherwise.

| You want to change | Go to |
|---|---|
| Colors and overall look | **App Theme**, the **Theme Store** for community themes, **Focus Border Color**, and **OLED Mode** for darker backgrounds, true black on Vivid |
| How big everything is | **UI Scaling** |
| Blur, backdrops and the focus animation (also the knobs that make older TVs faster) | **Browsing Background Blur** and **Focus Expansion Animation**, **Home Screen Backdrop** under Home Screen (Off, Full Screen, Corner or Top), **Details Screen Backdrop** under Details Page, **Library Backdrops** under Libraries, and Settings > General > **Performance**, where **Smooth Scrolling** can be turned off if scrolling stutters |
| Where the navigation bar sits and what's on it | **Navigation Bar**: Top Bar or Left Sidebar, **Top Bar Style** (Classic, Tabline or Atlas) or **Sidebar Style** (Classic, Reel or Mosaic), color and opacity, which buttons show, and whether each library gets its own button |
| The big banner at the top of Home | Home Screen > **Media Bar**: six styles or off, which libraries, collections and external lists feed it, **Sort Order**, auto advance, trailer previews (off by default) and their volume, its own ratings, and **Peek Home Rows** to show the first row along its bottom |
| How Home's rows look | Home Screen > **Rows** > **All rows**: the **Row Type**, Carousel (the default), with the focused title's details in a panel under the row, Modern or Classic, and the **Image Type**. Open a row on the same screen to give it its own look |
| Which rows are on Home and in what order | Home Screen > **Rows**, with the rows you have on at the top and the rest grouped by kind below. **Row Options** has the per-row settings, like Continue Watching's **Default Action** |
| What the focused card does | Home Screen > **Media Preview**: Off, Media Preview for a short clip, or Trailer Preview for the whole trailer |
| How a movie or show page is laid out | **Details Page**: **Details Screen Style** picks Frost (the default), Modern, Spotlight, Nouveau, Minimalist, Stage, Premiere, Quick Look, Marquee or Classic. Also background opacity, **Metadata Row** for which details show and in what order, **Sections** to hide parts like Reviews or Streaming services, and the spoiler toggles that hide descriptions and use series artwork instead of episode stills. **Show Full Date**, **Show Original Title**, **Backdrop Duration**, **Shuffle Backdrops** and your **Personal Rating Style** are here too |
| Your profile picture | Open the account menu from your picture in the navigation bar and pick **Choose an avatar**. It needs Moonbase and works on Jellyfin, Emby and Silo, but not yet with Silo on Fire TV and Xbox |
| Which libraries show up at all | Libraries > **Library Visibility** |
| A screensaver for burn-in, with your own artwork | **Screensaver**: timeout, dimming, what it shows and which libraries it draws from, and **Show During Music and Audiobooks** |
| Let the TV's own screensaver and sleep take over | Screensaver > **Let TV Sleep After**, on LG and Samsung. It closes Moonfin after 15 minutes to 2 hours without a button press, and stops anything paused first so it keeps its resume point |
| Labels like 4K or HDR on posters, and progress bars on Home and in libraries | **Poster Labels** under Display, when a Moonbase admin set some up, and **Hide Watch Progress** and **Hide Unwatched Count**, under Home Screen > Looks for Home and under Libraries for library pages |
| Theme music on detail pages, seasonal decorations | **Theme Music** under Details Page, and **Seasonal Effects**, where **Focus Follower** turns off the holiday sprite that follows focus on Home |

With the Moonbase plugin these choices sync between your devices.

## Parental controls and a PIN

Under Settings > **Account**:

- **PIN Code** asks for a four-digit PIN before your account opens. Turning on **Enable PIN Code** asks you to set it, and each account on the TV has its own. With the Moonbase plugin the PIN is kept on the server, so it's the same on every device and the server counts the wrong guesses. Without it, or when the server can't be reached, the PIN on the TV is used, stored as a hash rather than the digits. After five wrong tries, each further guess makes you wait, starting at 30 seconds and growing to as much as 15 minutes. Turning it off, changing it or removing it asks for the current PIN, and **Forgot PIN?** on the PIN screen clears it once you sign in again with your password or Quick Connect.
- **Parental Controls** lists the age ratings found on your server, mildest first. Blocking one also blocks everything stronger than it, so blocking PG-13 blocks R and NC-17 too. Ratings Moonfin can't rank sit under **Only blocks itself**. See below for where it applies.
- **Kids Mode** gives a child a simpler app and locks the way out with a PIN. See below.
- **Always Authenticate** forces the password every time instead of the stored sign-in.

Combined with a separate server user for each child, this keeps grown-up libraries out of reach on a shared TV.

### Blocked Ratings

A blocked rating works everywhere: home rows, search, suggestions, favorites, libraries, genres and people pages, and playback, including SyncPlay and the next episode. A blocked title that's opened some other way shows a padlock and "This isn't available", and it won't play. An episode without its own rating goes by its series' rating. Anything with no rating at all still shows, except in the media bar, which leaves it out once you've blocked a rating.

The list is kept on the TV for each server and user, and it doesn't sync to your other devices, so locking down the kids' TV doesn't lock down your phone.

### Kids Mode

Open Account > **Kids Mode** and choose a four-digit PIN. You pick a new PIN every time you turn it on, and it's cleared when you turn Kids Mode off. While it's on:

- **Home** has big buttons for **My Shows**, **My Movies** and **My Games**, one big Keep watching card, the newest movies and the shows they watch most. My Games only shows when they have a game library.
- **My Shows and My Movies** have **Say it**, which uses the TV's own voice input, and **Spell it**, a letter pad. Any word in a name can match, so B finds Clifford the Big Red Dog too. Search in the navigation bar opens My Shows.
- **Show and movie pages** have one big Play button, **Favorite**, **Surprise me** on shows, and every episode as a big numbered picture that plays when it's picked.
- **The player** has big buttons, a star on the progress bar, a **Words on screen** switch for subtitles and an Up next card.
- **Settings** shrinks to leaving Kids Mode, and its search is hidden. **Exit Kids Mode** takes the PIN and brings the full app back.
- Libraries, Live TV, Seerr, the Calendar and Watch Parties leave the navigation bar, and search leaves out Seerr results.
- A wrong PIN gets the same growing wait as the sign-in PIN.

**With Moonbase**, the server admin can pick which shows, movies and games a child sees, and who the grown-ups are. Settings then has an extra button, like **Ask Mom or Dad**. It sends them a message, they answer from their own device, and a yes turns Kids Mode off without the PIN. With nothing picked, My Shows and My Movies show everything the account can see.

Kids Mode is off by default and stays on the TV you turned it on for rather than syncing. Your own layout comes back untouched when you exit. Keep watching still comes from the account's own history, so anything a grown-up started on that account can show up there. Blocked Ratings is what keeps that out.

## More than one server

Add servers from the server screen and turn on Appearance > Libraries > **Multi-Server Libraries** to browse them as one. Content carries a badge for the server it came from, and watch progress is tracked on the right server. Account > **Sort Servers By** orders the list.

With Multi-Server Libraries on, **Merge Libraries by Type** on the same screen shows every server's movie libraries as one Movies library and their show libraries as one TV Shows library. A title on several servers is listed once with a badge for how many have it, and opening it asks which server's copy to use.

## Silo servers

Moonfin signs in to Silo through Silo's own API. Add it by its address, including the port, which is usually 8090 with Silo's Docker setup and 8080 otherwise, or pick it from the servers Moonfin finds on your network.

- **Signing in.** Choose **Quick Connect** for Silo's 8-digit code and a QR code for its approval page, or **Password**. A temporary password asks you to choose a new one.
- **Profiles.** Every profile on the account is saved as a user, and Switch User opens after sign-in so the household can pick. Profile PINs are Silo's own, and Settings > Account > **PIN Code** sets, changes or removes them on the primary profile or as an admin. Untick **Remember PIN on this device** on the PIN screen and the profile asks for its PIN at every start, return and switch.
- **Requests** use Silo's own requests, so no Seerr is needed. A request that failed can be removed.
- **Report Issue** on a title's page tells the admins what's wrong with it, and you can follow your reports on the Requests page.
- **Moonbase for Silo**, the Moonbase plugin installed in Silo, adds settings sync, server messages, themes, avatars, ratings, studio logos, reviews and log uploads.
- **Sign Out** on any Silo profile signs the whole Silo account out.
- Live TV, music, playlists, SyncPlay and retro games aren't available on Silo. Live updates and the Watch Party on LG and Samsung need a recent Silo build.

## Watching together

A watch party plays the same movie or episode for everyone in it, each on their own device, and keeps you all in step. Your server needs the Moonbase plugin 3.1.0 or newer, or Moonbase for Plex. On a Jellyfin server without it, the same button opens SyncPlay instead. Silo has a Watch Party of its own, see [Watch Party on Silo](#watch-party-on-silo). The navigation bar's **Watch Parties** button and the Watch Parties settings section were called SyncPlay before 3.1.0.

Watch Parties are on by default under Settings > Playback > **Watch Parties**, where **Open Watch Parties** opens the Watch Parties screen. **Watch Parties Button** under Appearance > Navigation Bar puts a **Watch Parties** button in the navigation bar that opens it too.

### Starting a party

1. Open the Watch Parties screen and pick **Start a watch party**. Or open a movie or show and pick **Watch with group**, which starts a party with it. A show or season stands for its next episode.
2. To pick or change what everyone watches, open a title and pick **Watch with group**.
3. Invite people. The lobby shows the room code, like `K7Q 29M`, and a QR code under **Send the invite**. Scan it with your phone to get the invite link, then send the link from your phone, or just share the code.
4. When everyone shows **Ready**, pick **Start for everyone**. Playback waits for everyone's player, 10 seconds at most, then counts down 3, 2, 1.

To let the room choose, set **Let everyone vote on movies** to On in the lobby. Add movies with **Search movies**, or with **Watch with group** on a movie's page. Everyone votes, and the host plays the one they want.

### Joining a party

- **From the list.** The Watch Parties screen has a tile for each party on your server that you can watch. Press OK on one to join, and enter the room PIN if it asks. On Jellyfin, SyncPlay groups show in the same list, each labeled **Watch Party** or **SyncPlay**.
- **From Home.** While parties are running, a **Watch Parties** row leads Home, ending with a **Start a watch party** card.
- **With a code.** Type it into **Join with a code** and pick **Join**. A whole invite link works there too.

You only see, and can only join, parties for something you're allowed to play.

### During the party

- A note at the top names whoever paused, resumed, skipped, joined or left.
- The last three chat messages show over the video and fade after a few seconds. **Show chat over the video** under Settings > Playback > Watch Parties turns that off.
- **Chat**, in the player controls, opens a bar with the people in the party, six reactions (Love, Haha, Wow, Sad, Fire and Popcorn), the quick replies **Haha**, **No way**, **Pause please**, **Brb** and **Again!**, and **Type** for your own message.
- **Your watch party**, next to it, lists everyone with their status: **In sync**, **Catching up**, **Buffering** or **Not watching**. **Leave** is there too.
- Only the host can play, pause and skip, unless the host lets everyone. A guest who tries sees "Only the host can control playback."

### Host controls

In the lobby or under **Your watch party** in the player, the host can:

- pick a person, then **Make host** or **Remove**
- turn on **Everyone can control playback**
- set a **Room PIN** of 4 to 8 digits for anyone who joins
- **Leave**, which hands the room to the person who joined earliest, or **End for everyone**

### Party alerts

Turn on **Party alerts** under Settings > Playback > Watch Parties to see a banner when someone on your server starts a party you can watch. It shows while Home is up, never takes focus, goes away after 8 seconds, and the party moves to the front of the Watch Parties row.

### SyncPlay on Jellyfin

On Jellyfin, **Start parties with** under Settings > Playback > Watch Parties picks whether **Start a watch party** makes a **Watch Party** or a **SyncPlay** group. You can join rooms of both kinds either way. SyncPlay isn't available on Emby or Plex.

- While you're in a SyncPlay group, details pages get a **Watch with group** button that starts the title for everyone in the group.
- When the group is already watching something you aren't, the SyncPlay dialog shows what's playing with a **Watch now** button that takes you straight into it.
- The SyncPlay screen shows the participants' avatars and the groups you can join, with a note that joining may replace your queue.
- Back out of a SyncPlay group's player and the group's dialog opens again, instead of the item's page.

A TV that drifts out of step catches up by jumping to where the others are. It never changes speed to close the gap. **Extra offset**, on the Watch Parties settings page, adds a fixed offset for a TV whose picture lags behind the others.

### Watch Party on Silo

On Silo, Watch Parties opens Silo's own rooms, and no Moonbase is needed.

- **Start a Watch Party**, or type a code into **Join with a code**.
- When people stopped at different points, the host can resume where anyone left off or start from the beginning.
- **Room settings** has **Guests can play and pause** and **Let everyone vote on movies**, and with Moonbase for Silo, **Subtitles for everyone**.
- The room plays the version the host picked.

## Controlling the TV from another app

While Moonfin is open, another Jellyfin app, like the Jellyfin web app or a phone app, can control it through the server. This isn't available on Plex or Silo servers. Pick the TV from that app's list of devices, then:

- Play, pause, stop, seek, and skip to the next or previous item.
- Change the TV's volume or mute it, and switch audio and subtitle tracks, repeat and shuffle.
- Send a message to the screen, or use the arrows and OK as a remote.
- Send something to play now, play next, or add to the end of the queue.

A phone remote can also open Search on the TV and type into it, with the results updating as you type.

## After Hours

Press OK on **Version** under Settings > About seven times to unlock After Hours, five small games made from Moonfin itself: Buffer Run, Fast Forward, Cable Crawl, Case Stack and Pixel Purge. Each game keeps a top 3 for the server with Moonbase 3.1.0, or for the TV otherwise.
