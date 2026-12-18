# Common Problems

Plain fixes for the things people ask about most on Samsung and LG TVs. Try the steps in order. If none of them help, the last section tells you what to send so someone can look into it.

## Can't connect to the server

1. **Open the address in a web browser on your phone, on the same Wi-Fi as the TV.** If the browser can't reach it either, the address or the network is the problem, not the TV.
2. **Check the port.** For an IP address or a plain name, Moonfin tries 8096 by itself. If the server uses another port, type it after the address, like `mynas:8000`. A Silo server usually needs `:8090`, or `:8080` outside Docker.
3. **Is the TV on the same network as the server?** Addresses like `192.168.x.x` or a plain name only work at home. A TV on a guest network can't see the rest of the house.
4. **Home-made (self-signed) certificate on an https address:** on LG, Fire TV and Xbox, turn on Settings > Account > **Allow Self-Signed Certificates**. On any device, the plain `http://` address works at home.
5. **Old LG TV and a Let's Encrypt certificate:** older webOS models don't trust modern certificates. Moonfin carries its own up-to-date certificate list for the app's own requests, so this usually works. If it still fails, **Allow Self-Signed Certificates** is the switch to try.
6. **Server version is not supported. Minimum: 10.9.0.** Your Jellyfin is too old for this app. Update the server.
7. **Is the server actually running?** Restart it, and check its firewall allows the port.

### The app says No Internet Connection

Moonfin only shows this screen when it really can't reach your server. The TV saying it's offline isn't enough. Moonfin asks the server first. So it's the same problem as above: check the server is running and the TV is on the same network, then press **Retry**, which asks the server again. Blocking the TV maker's own servers, with a Pi-hole for example, doesn't cause it.

## Login failed

- Usernames and passwords are case sensitive, and the TV keyboard makes it easy to hit the wrong page of symbols. Check what you typed, or sign in with Quick Connect instead.
- After several wrong attempts the server locks the account for a while. An admin can unlock it.
- **This account can't sign in right now:** the server refused the account itself, not the password. It's outside its allowed hours, locked or disabled, and only the server admin can change that. If the allowed hours end while you're watching, a **Time's up** screen says when the account can be used next.
- **Quick Connect is disabled** means an admin has to turn it on under the Jellyfin Dashboard > General. Codes expire after a few minutes, so ask for a new one if it sat on the screen.
- **Emby Connect** needs the server to be linked to your Emby Connect account on the Emby side.
- **Too many attempts. Try again in...** after a wrong PIN: the sign-in PIN and Kids Mode make you wait after five wrong tries, longer with each one, up to 15 minutes. Wait it out and try again. If you've forgotten the sign-in PIN, **Forgot PIN?** on the PIN screen clears it once you sign in again with your password or Quick Connect.
- **Plex:** if the code on the TV expires before you approve it at plex.tv/link, go back and start again for a new one. Plex Home users each need their own PIN.
- **Silo:** a temporary password asks you to choose a new one, and if Moonfin says the password has to be changed in Silo's web app, do that first. When it says the Silo server needs a newer version of Moonfin, or is too old for this one, update whichever it names. A Silo profile with **Remember PIN on this device** unticked asks for its PIN every time, which is on purpose.

## Installing fails, or the app vanished

**Samsung**

- Apps2Samsung can't find the TV: the IP address you typed into the TV's Developer Mode window must be the PC running Apps2Samsung, both must be on the same network, and the TV must be fully restarted (power off, not just standby) after turning Developer Mode on.
- Developer Mode won't open: on the Apps screen press 1, 2, 3, 4, 5 on the remote in a row, without pausing.
- "Install failed" or a permission message on a TV that used to work: turn Developer Mode off, restart, turn it on again with the PC's current IP.

**LG**

- The app disappeared: Developer Mode's timer ran out and the TV removed the apps installed with it. Moonfin renews the timer each time you open it (Settings > Account > **Keep Developer Mode Active**), so this happens when the TV sat unused or offline for longer than the timer. Turn Developer Mode on again and install Moonfin again. If the TV will go unused for a long time, press **Extend** in the Developer Mode app first. The Homebrew Channel route doesn't expire.
- Dev Manager Desktop or `ares-setup-device` can't connect: Key Server must be on in the Developer Mode app, and the passphrase changes each time the TV restarts. Re-enter it.

Full steps for both are on [Installation and Sideloading](Installation-and-Sideloading).

## Video is blurry, stutters, or the server gets loud

When the TV can't play a file as it is, the server converts it on the fly. That is called **transcoding**. It makes the server work hard, can look softer, and stutters if the server can't keep up. Moonfin plays files untouched whenever it can, so transcoding means something in the chain said no.

| Reason | Fix |
|---|---|
| Slow Wi-Fi to the TV | Use a network cable. A 4K file needs a steady, fast connection |
| A quality limit is set | Playback > Quality & Decoding > **Max Resolution** should be **Auto**. **Max Streaming Bitrate** on Auto follows LG's published limits: 40 Mbps on a Full HD TV, 60 Mbps on a 4K TV (50 on webOS 3) and 100 Mbps on an 8K TV. A 4K remux above that gets transcoded, so pick a higher value if your network keeps up |
| **Prefer Transcoding** is on | Turn it off in the same screen. Leave **Force Direct Play** off too. It's a debug switch that skips every check, so a file the TV can't handle gets sent anyway and fails or freezes instead of being converted |
| The audio track is something the TV can't play | Pick another audio track before playing, or set up passthrough if you have a receiver (next section) |
| A 4K file on a Full HD TV | The TV can't show 4K, so Moonfin asks for 1080p and the server converts it. That's expected |
| Dolby Vision profile 7 on a Samsung without Dolby Vision | The server remuxes it with the Dolby Vision taken out, which leaves the HDR10 picture. A remux only repackages the file, so it's easy on the server, and it's on purpose. Nothing to fix |
| Dolby Vision in an MKV on an LG older than webOS 25 | Those sets don't show Dolby Vision from an MKV, so the server remuxes it. Nothing to fix |
| HEVC inside a .ts file on a Samsung older than Tizen 6 | Those sets can't direct play it, so the server repackages it. 2018 and newer sets keep the HEVC video, which is easy on the server |
| You picked audio codecs under **Transcode Audio Codecs** | The server converts those on purpose. Playback > Audio lists them |
| DVD or DVB picture subtitles | The server has to burn them in. Choose a text subtitle track instead |

To see what happened: turn on logging (Settings > About > Diagnostics & Logging), play the item again, and the report names who declined direct play and why. See [Collecting Logs](Collecting-Logs).

## No sound, or no sound on some movies

- **Playing through the TV's own speakers:** TVs can't play DTS or TrueHD. Go to Playback > Audio and set **Passthrough** to **Auto**. If a film is still silent, set **Downmix to Stereo** on for that TV.
- **A soundbar or AV receiver over HDMI ARC or eARC:** set Passthrough to **Auto**. If the receiver supports more than Auto detects, open **Passthrough Settings** and allow the formats it handles.
- **On LG**, TrueHD doesn't reach the receiver from an app, only from a device on one of the TV's HDMI inputs. The one exception is a rooted TV that was changed to allow it, see [Playback and Codecs](Playback-and-Codecs#audio). Moonfin plays another track in the same language when the file has one, or has the server convert the TrueHD track. Atmos still comes through on Dolby Digital Plus (E-AC3) Atmos tracks.
- **An LG on webOS 23 or newer is silent on DTS films:** update Moonfin. DTS is now only offered when the TV says it can play it, so the server converts it for sets that can't.
- **A 2018 to 2020 Samsung is silent on some films:** update Moonfin. Sets older than Tizen 6 play E-AC3 silently when the server copies it into a stream, and current versions ask for AC3 instead.
- **On Xbox the receiver only ever shows PCM:** that's the default, the console decodes the sound itself. Turn on **Passthrough (Experimental)** under Playback > Audio, and **Allow passthrough** in the console's Settings > General > Volume & audio output.
- Typing silent, silence or no sound into the Settings search finds **Passthrough**.
- **Sound out of sync:** the player has an audio delay control. Small offsets are normally the TV's picture processing, try the TV's game or PC picture mode.

## Subtitles missing, wrong, or ugly

- Pick the track on the movie or episode page before playing, or from the player's Subtitles button.
- When subtitles load on their own is decided by Playback > Subtitles > **Subtitle Mode**, together with the default language there.
- Size, position, colors and background are under **Subtitle Customization**. HDR films use the separate HDR style if it's on.
- Picture subtitles (PGS) and styled subtitles (ASS/SSA) render on the TV when **PGS Direct Play** and **ASS/SSA Direct Play** under Playback > Subtitles are on. If one type looks wrong, turn its toggle off and the server takes over.
- **On LG, the first styled (ASS/SSA) lines are missing** when a film starts or resumes: they take a few seconds to load on a slower TV. Turn on Playback > Subtitles > **Wait for ASS/SSA subtitles** and the video waits up to 15 seconds for them.
- **On LG, picture (PGS) subtitles take a long time to appear:** PGS inside an MKV that direct plays is read straight from the file, so it shows from the start. Anything else, like a transcode or an MP4, waits for the server to pull the subtitle track out of the whole file first, which can take minutes on a big remux. If an MKV still waits, it's one Moonfin can't read this way, and it falls back to the server's copy.
- **On LG, embedded SRT subtitles take a while to appear, or never do:** turn on Playback > Subtitles > **Read embedded text subtitles from the file**. SRT tracks inside an MKV then show without waiting for the server to extract them, even on a server that can't extract at all.
- No suitable track? The details page can download one, if the server has the OpenSubtitles plugin. The search uses your **Default Subtitle Language**, or the languages picked under **Subtitle Download Languages**.

## The menus are slow or the picture stutters while browsing

Older and cheaper sets don't have much power. In Settings:

- Set General > **Performance** to **Performance**.
- Under Appearance, turn **Browsing Background Blur** off, and turn off **Home Screen Backdrop** (Home Screen), **Details Screen Backdrop** (Details Page) and **Library Backdrops** (Libraries).
- Turn Appearance > **Focus Expansion Animation** off.
- If rows stutter as they glide to the focused card, turn off General > **Smooth Scrolling**, in the Performance section.
- Under Appearance > Home Screen, set **Media Preview** to Off, and under its **Media Bar** turn off trailer previews or the whole media bar.

## The picture is wrong (colors, HDR, zoom)

- Colors off in Dolby Vision or HDR: check the TV's HDMI input mode if the server is on a box, and the TV's picture mode. Most Samsung TVs can't show Dolby Vision, so Dolby Vision files play their HDR10, HDR10+ or HLG layer there by design.
- A Dolby Vision film freezes a couple of minutes in on a Samsung: update Moonfin. On a Samsung that can't decode Dolby Vision, current versions have the server remux profile 7 files with the Dolby Vision taken out, which is what stops the freeze.
- Black bars where there shouldn't be, or a cropped picture: Playback > Player > **Player Zoom Mode**. **Zoom to Fill** fills the screen by cutting off the edges, it doesn't look for black bars.
- The time shown in the app is wrong: General > **Clock Offset**.

## Xbox

- The Device Portal refuses the install with error `0x80073cf3`, saying the package depends on a framework such as `Microsoft.UI.Xaml.2.8` that was not found: the five `.appx` files from the `Dependencies` folder weren't added. Run the install again, tick **Allow me to select framework packages** before clicking Next, and choose all five. See [Installation and Sideloading](Installation-and-Sideloading#xbox).
- The same error with all five `.appx` files added: the console most likely already has an older copy of that framework from another sideloaded app, and the portal keeps the old copy instead of taking the newer one from the dependency list. Install the framework on its own first, with **Add** and `Dependencies/Microsoft.UI.Xaml.2.8.appx` chosen as the package (no box to tick), **Next**, then **Start**. Repeat for any other framework the error names, then install Moonfin again.
- Text and posters look a little soft on a 4K set: the console draws every app's interface at 1080p and scales it to the TV. Plex and Jellyfin look the same, and video is not affected, it plays at 4K and in HDR.
- Can't sign in to a server with a self signed https certificate: use the server's http address for now. The setting that allows untrusted certificates can't be reached before sign in.
- An HDR film looks flat and far too bright: update Moonfin. 2.10.0 marks the frames as HDR and switches the display.
- Something plays wrong through the console's player: Playback > Quality & Decoding > **Console Video Player** turns it off for the next playback, and tell us which file it was.

## Home screen is empty or rows are missing

- Rows can be switched off. Check Appearance > Home Screen > **Rows**, where the rows that are off sit under the headers below the ones that are on.
- Settings only shows **Exit Kids Mode**: Kids Mode is on, and it keeps only My Media, Recently Added and one Continue Watching and Next Up row on Home. Exit it with its PIN.
- Some titles are missing everywhere, not just on Home: check Account > **Parental Controls**. Blocking a rating also hides everything rated stronger.
- A library can be hidden under Appearance > Libraries > **Library Visibility**.
- Rows from Seerr, IMDb, TMDB, MDBList, JustWatch and calendars need the Moonbase plugin enabled under Account > Settings Sync > **Moonbase**, and on Plex they need Moonbase for Plex. These rows have no switches of their own, and they're listed under Rows only while Moonbase can fill them. The JustWatch rows, the newer TMDB and Streaming Services rows other than Trending All (Daily), and game library rows need Moonbase 3.1.1.
- **The Upcoming Movies and Upcoming Series rows are gone since 3.1.0:** they now need Moonbase 3.1.0 on the server, like the Calendar. They come back once the server plugin is updated.
- If a whole server's rows are gone, go to the server screen and check it's still connected.

## Watch Parties, the Calendar or smart search don't show up

- **Watch Parties need Moonbase.** On Jellyfin and Emby that's the Moonbase plugin 3.1.0 or newer, and on Plex it's Moonbase for Plex. Without it, Settings > Playback > Watch Parties says Watch Parties need Moonbase on this server, and on Jellyfin the button opens SyncPlay instead. If it says Watch Parties are turned off on this server, the server admin switched them off.
- Silo has its own Watch Party and needs no Moonbase, but on LG and Samsung it needs a recent Silo build.
- **No Calendar button:** the Calendar needs Moonbase 3.1.0 with Seerr set up, or Moonbase for Plex, and **Show Calendar Button** under Appearance > Navigation Bar has to be on.
- **No Smart Search rows:** a server admin has to turn smart search on in Moonbase, and the search needs two or more words.

## Seerr buttons don't appear, or requests fail

- Account > Settings Sync > **Moonbase** must be on. If the server doesn't have the plugin, it has to be installed on the Jellyfin or Emby server first. On Plex, Seerr comes from Moonbase for Plex, and under Integrations > Seerr you pick **Plex Account**. On Silo, the request screens use Silo's own requests, so there's no Seerr to set up.
- Then sign in under Integrations > **Seerr**. Nothing else is entered on the TV, the Seerr address lives in the plugin's settings on the server.
- Browsing works but requests fail: recheck the Seerr URL in the plugin's configuration on the server.
- A request is stuck downloading: the download bar says why, like Stalled, Queued or Download failed. With Moonbase it shows the Radarr or Sonarr reason too, like Import blocked or Not found yet, and admins get **Get a different release**.
- Behind a reverse proxy, the `/Moonfin/` paths must be forwarded. See the plugin's [Reverse Proxy and Seerr](https://github.com/Moonfin-Client/Plugin/wiki/Reverse-Proxy-and-Seerr) page.

### A title shows "4K - Deleted" but the 4K file plays fine

Moonfin shows what Seerr reports, and Seerr tracks HD and 4K as two separate states. A title marked available in HD and deleted in 4K renders exactly as that badge. The usual cause is one Radarr added to Seerr twice, once as the normal server and once as the 4K server, where the 4K entry lost its 4K flag. Open Seerr's Radarr settings, confirm the entry you use for 4K is still marked as a 4K server, set it back if not, and rescan. Seerr advises against adding the same Radarr twice. Tracked upstream as [seerr#2953](https://github.com/seerr-team/seerr/issues/2953).

## The remote does something odd

- The app closes when you press Back on the home screen: that's how Back works at the top level. General > **Confirm Exit** adds a yes or no first.
- Fast forward does nothing during Live TV: you can only seek inside what the stream has held so far, never past live, and a channel only rewinds once its stream holds at least a minute. Live TS streams on Samsung can't rewind at all.
- A strip of channels slides up during Live TV: pressing Up there opens the channel changer. Down or Back closes it.
- A game controller doesn't work in games: see the plugin's [Retro Games](https://github.com/Moonfin-Client/Plugin/wiki/Retro-Games) page.

## The app says a new version is available

Moonfin checks GitHub once a day. On Samsung and LG, choose **Download Update** and then **Restart to Update**. If the panel only offers the release notes, that release needs the new file installed the same way as the first time. **Download Failed, Try Again** means the TV couldn't reach GitHub or the download didn't check out, so try again once the TV is online. Fire TV and Xbox update through their stores or by installing the new file. See [Updating](Installation-and-Sideloading#updating). The notice can be turned off under Settings > About > **Update Notifications**.

## Still stuck

1. Follow [Collecting Logs](Collecting-Logs). It takes two minutes and is usually the difference between a fix and a shrug.
2. Open a [GitHub issue](https://github.com/Moonfin-Client/Smart-TV/issues) with the report, your TV model and OS version (Settings > About > Device), the app version (Settings > About > APP INFO), and what you expected to happen.
3. For quick questions, the [Discord](https://discord.gg/moonfin) is friendly.
