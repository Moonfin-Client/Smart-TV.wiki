# Getting Started

Moonfin is on your TV. This page gets you from the first screen to watching something, in about five minutes with the remote. If it isn't installed yet, see [Installation and Sideloading](Installation-and-Sideloading).

## Have these ready

1. **A Jellyfin, Emby or Plex server** that is switched on. Jellyfin needs to be version 10.9 or newer. Emby 4.8 and newer works. For Plex you only need a Plex account that can reach the server.
2. **The server's address** for Jellyfin or Emby. Plex finds its servers from your account, so you can skip this. It's the same thing you type in a web browser to reach it. Examples:
   - `http://192.168.1.20:8096` (a server on your home network)
   - `http://mynas:8096` (a home server by name)
   - `https://jellyfin.example.com` (a server reachable from anywhere)
3. **A username and password** on that server, or your Plex account. If someone else runs it, ask them.

Don't know the address? On the computer that runs the server, open its web page and copy what's in the browser's address bar, up to the first single slash. Or ask the person who runs it.

## Step 1: Add your server

1. Open Moonfin. Servers on the same network as the TV, Plex servers included, show up under **Discovered Servers**. Select one and skip to Step 2.
2. Otherwise choose **Add Server**. It asks how you'd like to connect: **Server Address** for Jellyfin or Emby, **Sign in with Plex**, or **Emby Connect**. For Plex, skip to Step 2.
3. With **Server Address**, the on-screen keyboard opens for the address.
   - You can leave out `http://` and the port. Moonfin tries `http` and `https`, and the standard ports 8096 and 8920, on its own.
   - If your server uses a different port, include it, like `mynas:8000`.
   - The **paste key** on the keyboard is handy if the address is long. Suggestions above the keys offer servers you typed before.
4. Choose **Connect**. Moonfin shows the server it found, with its name and version, so you can check it's the right one. Choose **Continue**, or **Use a different address** to go back.

If you get **Unable to connect to server**, open the same address in a browser on your phone while on the same Wi-Fi. If the browser can't reach it either, the address or the network is the problem, not the TV. See [Common Problems](Common-Problems#cant-connect-to-the-server).

Servers you've used before are kept under **Saved Servers**, together with the users that signed in on them, even while a server is offline.

## Step 2: Sign in

Pick your name under **Who's watching?**, or choose **Add User** if you aren't listed.

**With Quick Connect (Jellyfin only):** when the server has it turned on, sign in opens on Quick Connect, so there's no password to type on the TV.

1. A short code appears on the TV. On Jellyfin 10.9 and newer a QR code sits next to it.
2. Scan the QR code with a phone that's signed in to the same server and approve it there. Or open the Jellyfin web page on a phone or computer where you're signed in, click your user icon at the top right, choose **Quick Connect**, type the code and confirm.
3. The TV signs in by itself within a few seconds.

If the TV says **Quick Connect is disabled**, the server admin has to turn it on under Dashboard > General in Jellyfin.

**With a username and password:** choose **Password**, type them with the on-screen keyboard, and choose **Sign In**. Usernames you used before are offered as suggestions.

**With Emby Connect:** choose it under Add Server and sign in with your Emby Connect email. It lists the servers linked to your account.

**With Plex:** choose **Sign in with Plex** under Add Server. Go to plex.tv/link on any device and enter the code shown on the TV, scan the QR code with a phone that's signed in to Plex, or choose **Sign in with a password**. Then pick a server from your account. If your account has Plex Home users, pick who's watching and enter their PIN.

If sign in says the account can't sign in right now, the server refused it. That usually means the account is outside its allowed hours, locked or disabled, so check with whoever runs the server.

Moonfin stays signed in afterward. Settings > Account > **Auto Login** chooses whether the last user signs in on launch, and **Always Authenticate** forces a password every time on a shared TV.

## Step 3: Answer the setup wizard

Right after the first sign-in Moonfin asks how you want it to look. Every choice shows a live preview built from your own library, so pick what looks nice. Nothing is permanent, it all lives under Settings > Appearance later, and Settings > About > **Run setup again** replays the whole thing. Choose **Skip setup** to accept the defaults.

| Question | What it decides |
|---|---|
| Where should navigation go? | Top Bar or Left Sidebar |
| How should the top of your Home screen look? | The media bar style: Moonfin, MakD, Bookshelf, Gallery, Banner, Aya, or Off |
| How should your rows look? | Classic (compact, more rows on screen) or Modern (larger cards with titles underneath) |
| How should a movie or show look when you open it? | Classic (everything centered in one stack), Modern (cinematic, with tabs for cast and extras), Spotlight (artwork first, with cards that open what they name), Nouveau (every section stacked down one page) or Minimalist (artwork, one play button and the episodes) |
| Pick a look | A color theme: Moonfin, Neon Pulse, Glass or 8-bit Hero |

It ends with a short tour of what else is in the app.

## Step 4: Find your way around

- **Home** shows Continue Watching, Next Up and the latest additions from each library, with the media bar on top.
- **The navigation bar** holds your libraries, Search, and optional buttons for Genres, Shuffle, Favorites, Live TV, Seerr and messages from your server admin. Which buttons show is under Settings > Appearance > Navigation Bar.
- **Select a poster** to open its page. From there you can Play, pick audio and subtitle tracks before playing, mark a Favorite, watch a Trailer, and see the cast, chapters and similar titles.
- **Hold OK on a poster** for a quick menu to play it, mark it watched, add it to your favorites, a playlist or a collection, and more.
- **Settings** is in the navigation bar. The search box at the top of Settings finds any setting by name and jumps straight to it.
- **Back** on the remote goes back one screen. On Samsung the Exit key leaves the app, and **Confirm Exit** under General can ask first.
- Inside the player, Left and Right seek, Up and Down show the controls, and OK plays or pauses. The [User Guide](User-Guide#the-player-with-the-remote) has the full list.

## Step 5: Settings worth a look on day one

You don't have to change any of these. They're the ones people most often want.

| If you... | Look at |
|---|---|
| Have an OLED TV | Appearance > **OLED Mode** |
| Find the menus sluggish | General > **Performance**. Auto picks for you, Performance is the lightest |
| Sit far from the TV, or close to it | Appearance > **UI Scaling** |
| Want different rows on Home, or a different order | Appearance > Home Screen > **Rows** |
| Want the skip buttons to jump a different amount | Playback > Player > **Skip Forward Length**, **Skip Back Length** and **Seek Step** |
| Have a soundbar or AV receiver | Playback > Audio > **Passthrough**. Auto is right for most setups |
| Want bigger or different-looking subtitles | Playback > Subtitles > **Subtitle Customization** |
| Share the TV with children | Account > **Kids Mode** for a simpler app locked with a PIN, **Parental Controls** to block ratings everywhere in the app, and **PIN Code** for your account |
| Have the Moonbase plugin on the server | Account > Settings Sync > **Moonbase**, for settings sync, Seerr, retro games and more |
| Have Seerr on the server | Integrations > **Seerr**, after the plugin is enabled. See [Seerr Setup](Seerr-Setup) |
| Worry about burn-in | Appearance > **Screensaver** |
| See the wrong time in the app | General > **Clock Offset** |
| Prefer the TV's own keyboard | General > **Keyboard Style** > **Native** |

## More than one server

Go back to the server screen (your avatar, or **Select Server**) and choose **Add Server**, then repeat Steps 1 and 2. With Appearance > Libraries > **Multi-Server Libraries** on, Moonfin shows the libraries from every connected server together, with a badge saying which server each came from.

## Things that need the server side

Some features only appear once the server has the pieces they need. Ask whoever runs the server if you want them.

- **The Moonbase server plugin** ([Jellyfin and Emby](https://github.com/Moonfin-Client/Plugin)) adds settings and home layout sync between devices, a sign in PIN that works on every device, Seerr, retro games and RomM account linking, messages from your admin, anime markers, reviews, upcoming air dates from Sonarr, external home rows, sorting by your personal ratings, and Watch Parties. On Plex, Moonbase for Plex, a companion service that runs next to Plex Media Server, adds Smart Search, the MDBList Watching Now row and Watch Parties, and the rest isn't available.
- **Seerr** is connected inside the Moonbase plugin. On the TV you only sign in. See [Seerr Setup](Seerr-Setup).
- **Subtitle downloads** need the OpenSubtitles plugin on the server.
- **Achievement Badges** need the third-party Achievement Badges plugin on a Jellyfin server. It isn't available on Emby, and Moonbase isn't needed for it. Once it's there, the badges show up under Settings > Integrations > **Achievement Badges**.

## What next

- The [User Guide](User-Guide) covers the remote inside the player, typing on a TV, and making the app look the way you want.
- If something doesn't work, [Common Problems](Common-Problems) has the usual fixes.
