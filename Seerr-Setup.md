# Seerr Setup

Seerr integration is optional. It runs through the **Moonfin server plugin**, which proxies requests through your Jellyfin server and avoids the CORS and cookie problems that TV webviews have with a direct connection.

## Setup

1. Install the [Moonfin Plugin](https://github.com/Moonfin-Client/Plugin) on your Jellyfin server.
2. In the Jellyfin admin dashboard, open the plugin's configuration and, under Integrations, enter your **Seerr server URL** and enable Seerr. There is no API key to enter.
3. On your TV, open **Settings**, **Plugin**, and enable the Moonfin plugin.
4. Still on the TV, sign in to Seerr once. Enter your credentials and choose how to authenticate, either your **Jellyfin** account or a **local** Seerr account.

You never enter a Seerr URL or API key on the TV, the plugin already knows how to reach Seerr. After that first sign-in, the plugin keeps your Seerr session on the server, so switching users or reopening the app reconnects you automatically.

## Why it works this way

The plugin acts as a server-side proxy, so your TV only ever needs to reach your Jellyfin server. Seerr itself does not need to be reachable from the TV, which means it can stay on an internal network or behind a reverse proxy that the TV cannot see.

Your TV talks to the plugin using your Jellyfin access token rather than cookies, because cross-origin cookies do not persist in either platform's webview. The plugin holds your Seerr login session on the server and makes requests to Seerr on your behalf.

## What you get

Once enabled, Seerr shows up throughout the app:

- Discover rows (Trending, Popular, Upcoming, My Requests, and more) that you can add to your home screen.
- A browse experience with filters for genre, studio, network, and keyword.
- Requesting in HD or 4K from the TV, with smart season selection for shows.
- Your pending, approved, and available requests in one place, with your remaining request quota and live download progress.
- Issue reporting with full comment threads, and collection browsing.
- Approving and declining requests from the TV if your account is a Seerr admin.
- Seerr results included in global search.
- Optional NSFW filtering using Seerr and TMDB metadata.

## Troubleshooting

- If the Plugin settings page reports that the plugin is not detected, confirm the plugin is installed and enabled on the server and that the TV is signed in to that same server.
- If requests fail but browsing works, recheck the Seerr URL in the plugin configuration on the server.
- If you run Jellyfin behind a reverse proxy, make sure it forwards the `/Moonfin/` paths. See the plugin's [Reverse Proxy and Seerr](https://github.com/Moonfin-Client/Plugin/wiki/Reverse-Proxy-and-Seerr) page.

### "4K - Deleted" on something you can actually play

If a title shows a **4K - Deleted** badge but the 4K file is in your library and plays fine, the problem is on the Seerr side rather than in Moonfin. Moonfin renders the availability Seerr reports, and Seerr tracks HD and 4K as two separate states. When it reports the title as available in HD and deleted in 4K, that badge is the correct rendering of what it was told.

This usually comes from having **one physical Radarr added to Seerr twice**, once as the normal server and once as the 4K server with a different quality profile. If the 4K entry loses its `is4k: true` flag, Seerr's scan can no longer tie the old 4K records to it, and the title comes back available in HD and deleted in 4K even though the file is a real 3840 pixel wide copy that plays.

To check and fix it:

1. Open Seerr's Radarr and Sonarr settings and confirm the entry you use for 4K is still flagged as a 4K server. The API response for that service should carry `is4k: true`.
2. If it isn't, set it back and run a scan again. The title flips to available in HD and unknown in 4K, and the badge goes away.
3. Seerr recommends not adding the same physical Radarr twice as separate normal and 4K servers. If you manage HD and 4K together, use two separate Radarr instances.

Tracked upstream as [seerr#2953](https://github.com/seerr-team/seerr/issues/2953), with a fix in [seerr#2227](https://github.com/seerr-team/seerr/pull/2227). Worth ruling this out before filing a Moonfin issue.
