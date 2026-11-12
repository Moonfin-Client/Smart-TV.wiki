# Seerr Setup

Seerr integration is optional. It runs through the **Moonfin server plugin**, which proxies requests through your Jellyfin server and avoids the CORS and cookie problems that TV webviews have with a direct connection. On Plex it runs through Moonbase for Plex instead, and Silo has requests of its own.

## Setup

1. Install the [Moonfin Plugin](https://github.com/Moonfin-Client/Plugin) on your Jellyfin server.
2. In the Jellyfin admin dashboard, open the plugin's configuration and, under Integrations, enter your **Seerr server URL** and enable Seerr. There is no API key to enter.
3. On your TV, open Settings > **Account** > **Settings Sync** and turn on **Moonbase**.
4. Still on the TV, open Settings > **Integrations** > **Seerr** and sign in once. Choose **Jellyfin Account** to use your normal server login, or **Local Account** for a Seerr-only account.

You never enter a Seerr URL or API key on the TV, the plugin already knows how to reach Seerr. After that first sign-in, the plugin keeps your Seerr session on the server, so switching users or reopening the app reconnects you automatically.

### On Plex

Plex can't run plugins, so Seerr comes through Moonbase for Plex, the companion service that runs next to Plex Media Server, once Seerr is set up there. Moonfin looks for it on port 32500 of the Plex server's host, or at the address in Settings > Account > Settings Sync > **Moonbase Address**. Moonfin signs in to Seerr with your Plex account by itself. Under Integrations > Seerr that shows as **Plex Account**, and **Local Account** is there for a Seerr-only account.

### On Silo

Silo needs no Seerr. The request screens, the Requests view and the Upcoming rows use Silo's own requests and calendar, and there's nothing to set up on the TV. Silo has nothing like Seerr's issues, people pages, collections or request quotas, so those parts show as empty.

## Why it works this way

The plugin acts as a server-side proxy, so your TV only ever needs to reach your Jellyfin server. Seerr itself does not need to be reachable from the TV, which means it can stay on an internal network or behind a reverse proxy that the TV cannot see.

Your TV talks to the plugin using your Jellyfin access token rather than cookies, because cross-origin cookies do not persist in either platform's webview. The plugin holds your Seerr login session on the server and makes requests to Seerr on your behalf.

## What you get

Once enabled, Seerr shows up throughout the app:

- Discover rows (Trending, Popular, Upcoming, My Requests, and more) that you can add to your home screen.
- A browse experience with filters for genre, studio, network, and keyword.
- Requesting in HD or 4K from the TV on one request sheet, with season picks for shows, ticks on the seasons you already have, and your remaining requests.
- The streaming services that carry a title in your region, on its details page.
- Your requests in one place as a poster grid you can filter by status, each with its type, who asked and when, and a download bar while it's on its way. The request dialog shows how many requests you have left.
- A download bar that says why a download is stuck: Stalled, Queued, Download failed, Paused or Downloaded, waiting for import. With Moonbase it reads the Radarr or Sonarr queue and shows the reason, like Import blocked or Not found yet, and admins get **Get a different release**.
- Notification choices under Integrations > Seerr > Notifications: New Request Notifications (for request managers), Request Updates, Issue Updates and New Media Added.
- A **Watchlist** tab in Favorites with your Seerr watchlist.
- Issue reporting with full comment threads, starting from a season or episode page when that's where the problem is, and collection browsing.
- Films missing from a collection you own, in release order with a badge, so you can request them from the collection's page. Turn this off with Integrations > Seerr > **Show Missing Collection Items**.
- Availability on posters and seasons, switched by **Show Seerr Availability Badges** in the same place, with **Badge Style** for a corner badge or a banner across the poster.
- Approving and declining requests from the TV if your account is a Seerr admin.
- Seerr results included in global search.
- Optional NSFW filtering using Seerr and TMDB metadata.

## Troubleshooting

- If Settings Sync says the plugin isn't there, confirm the plugin is installed and enabled on the server and that the TV is signed in to that same server. On Plex, check that Moonbase for Plex is running and answers on port 32500, or that **Moonbase Address** points at it.
- If requests fail but browsing works, recheck the Seerr URL in the plugin configuration on the server.
- If you run Jellyfin behind a reverse proxy, make sure it forwards the `/Moonfin/` paths. See the plugin's [Reverse Proxy and Seerr](https://github.com/Moonfin-Client/Plugin/wiki/Reverse-Proxy-and-Seerr) page.

### A title shows "4K - Deleted" but plays fine

That badge is Seerr's own report, not a Moonfin mistake. The cause and the fix are on [Common Problems](Common-Problems#a-title-shows-4k---deleted-but-the-4k-file-plays-fine). Worth ruling out before filing a Moonfin issue.
