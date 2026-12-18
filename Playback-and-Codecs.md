# Playback and Codecs

Moonfin uses each TV's own native video pipeline rather than a single generic player, so playback is hardware accelerated on both Samsung and LG. You don't need to configure any of this, the app works it out per TV.

## In plain words

- **Direct play** means the file goes to the TV exactly as it is. Best quality, no work for the server.
- **Transcoding** means the server converts the file on the fly because the TV can't play some part of it. It needs a strong server, can look softer, and stutters when the server can't keep up.
- Moonfin direct plays whenever it can. It builds a profile of what your exact TV can decode and tells the server, so a transcode only happens when something really can't be played as is.
- If playback looks worse than you expect, or the server gets loud when you press play, start with [Common Problems](Common-Problems#video-is-blurry-stutters-or-the-server-gets-loud). The rest of this page is the detail behind those fixes.

## Video pipelines

| Platform | Pipeline |
|---|---|
| Samsung (Tizen) | Samsung **AVPlay** |
| LG (webOS) | **Starfish** through a shared HTML5 video element |
| Fire TV (Vega OS) | The stick's **WebView**, driven by the same player code as LG |
| Xbox | The **console's own player**, driven by the page's video element, with the WebView's player as a fallback |

Samsung and LG sets decode H.264, HEVC, HDR10, HLG, and Dolby Vision in hardware where the TV supports it. The Fire TV WebView decodes H.264, HEVC and VP9, with no AV1, Dolby or DTS decoding, so those tracks are transcoded by the server.

### Fire TV

- HEVC direct plays up to 120 Mbps, and **Max Streaming Bitrate** on Auto asks the server for up to 120 Mbps, so a high bitrate remux isn't re-encoded down.
- On demand transcodes play through hls.js with 2 second segments and small buffers, because the stick's own HLS player runs out of memory on high bitrate streams. PCM audio in MKV direct plays.
- The stick's player always plays a file's first audio track, so picking another track has the server remux the stream with that one.
- The Fire TV Stick 4K and the 4K Select direct play 4K with their output set to 1080p, since they decode 4K and scale it down themselves, instead of the server re-encoding every 4K title.
- Dolby Vision profile 7 direct plays as its HDR10 base layer instead of being transcoded.
- The Fire TV Stick HD is sent H.264 at a level it can decode.
- Trailers play at 1080p, with the picture and the original soundtrack kept in sync side by side.

### Xbox

On Xbox the picture does not go through the browser engine at all. The app's interface is a see-through WebView, and the video plays underneath it in the console's own player, fed by FFmpeg, with the app's controls and subtitles drawn on top. That is what makes HEVC, 4K and HDR possible on the Series consoles, whose browser engine refuses HEVC outright.

- **Video:** H.264 and HEVC, 8 and 10 bit, decode in hardware on every console from the One S up, with 4K on the One X and the Series consoles. MPEG-2, MPEG-4 and VC-1 play as they are. VP9 and AV1 are transcoded.
- **HDR:** HDR10 files play as HDR10 and the console switches the display to HDR10 for them and back after. HLG is transcoded.
- **Dolby Vision:** when the console and the TV both support it, Dolby Vision profiles 5, 7, 8.1, 8.2 and 8.4 direct play in Dolby Vision, and passthrough still works with it. **Dolby Vision** under Settings > Playback > Quality & Decoding (on by default, and only offered where it works) turns it off. With it off, or without Dolby Vision on the console or TV, files with an HDR10 base layer (profiles 7 and 8.1) play as HDR10, and profile 5, which most web-dls use, has no base layer and is transcoded.
- **Audio:** AAC, MP3, FLAC, PCM, AC3, E-AC3, DTS, DTS-HD, TrueHD, Opus and Vorbis are all decoded by the player, so no sound format forces a transcode, and the console sends the decoded sound on as PCM.
- **Passthrough (Experimental)**, under Settings > Playback > Audio, sends TrueHD, DTS and Dolby Digital tracks to the receiver as they are, by opening the file with the system's own reader instead of FFmpeg. It needs **Allow passthrough** on in the console's Settings > General > Volume & audio output, and takes effect on the next video. If the system reader can't open a file, FFmpeg takes over. 7.1 transcodes come in fMP4 segments, since MPEG-TS can't carry 7.1 AAC, and Playback Information shows what's sent to the console.
- **Containers:** MP4, MKV, MOV, WebM and MPEG-TS direct play, Emby's MPEG-TS live channels included. Transcodes come as HLS through the system's own adaptive player, and keep the HEVC video when only the audio needs converting.
- **Subtitles:** text, ASS and PGS subtitles are drawn by the app as on the other platforms. DVD and DVB bitmap subtitles are drawn by the console player itself, out of the file it is playing, so a DVD rip with its subtitles on still direct plays.
- The automatic bitrate limit follows the console's network link, since a console is often on Wi-Fi.

**Console Video Player**, under Settings > Playback > Quality & Decoding, turns it off and goes back to the browser engine's player, which decodes H.264 only on the Series consoles. It is there for when something looks wrong, and the next playback uses whichever is set.

## Direct play and fallback

Moonfin tries the cheapest path first and falls back only when it has to:

1. **Direct play** the original file when the TV can decode it.
2. **Native transcode** through the server when it can't.
3. **hls.js** as a final fallback.

Moonfin builds an accurate per-TV codec profile from what the device actually reports it can play. That means more content direct plays and less server CPU is spent on transcodes.

**Playback Information** in the player says in plain words why a file is transcoding, for example a codec the TV can't play or a bitrate over the streaming limit, along with how the audio is delivered and what was converted from what. On every TV except Samsung it also has **Show Playback Stats**, which keeps the buffer and bitrate on screen while you watch, plus network activity on some converted streams.

Moonfin never asks for a picture bigger than the screen. On a Full HD TV, video is capped at 1080p, so a 4K file gets converted down to 1080p instead of arriving in a size the TV can't play. 4K TVs are capped at 4096x2160, and 8K TVs aren't capped. This applies even when **Max Resolution** is set to **Auto**. The Fire TV Stick 4K and 4K Select count as 4K even with their output set to 1080p.

<details>
<summary><b>Advanced:</b> codec notes</summary>

- **MPEG-2** direct plays on Tizen when the server approves it, so DVD rips play without a transcode.
- **Xvid and DivX** direct play on Tizen, within the limits Samsung lists. A file the TV turns down is converted by the server.
- **MP4 files Jellyfin labels as mov** direct play on Tizen, with HEVC, AV1 and VP9 inside them too, instead of being remuxed.
- **16-bit stereo PCM** direct plays on Tizen at up to 48 kHz, Plex's PCM included.
- **1080p H.264 at Level 5.0 or 5.1 on a UHD Samsung** is re-encoded to a level the set plays. Samsung only specifies those levels for 4K sources, and AVPlay failed to start when the server copied the video.
- **Anamorphic H.264** direct plays on Tizen 6 and newer, which show non-square pixels at the right shape. Older sets have the server convert it.
- **A stream AVPlay turns down while preparing** falls back to the server instead of failing with "stream preparation failed".
- **HEVC in TS containers** direct plays only on Tizen 6 and newer. On 2018 to 2020 sets the server repackages those files into its own TS stream with the HEVC video copied, and does the same for anything else that needs a remux, instead of encoding H.264.
- **Dolby Vision on Samsung sets that can't decode it.** Most Samsung TVs don't show Dolby Vision, so Moonfin sends them the layer underneath when the file has one they can play:
  - Dolby Vision over an HDR10 or HDR10+ base (profile 8.1, for example) direct plays as HDR10 or HDR10+ on any HDR10 panel.
  - Dolby Vision over an HLG base direct plays as HLG on sets that handle HLG, and over an SDR base it direct plays anywhere.
  - Profile 7 files with an enhancement layer only direct play on a Samsung that decodes Dolby Vision. On every other Samsung the server remuxes them with the Dolby Vision taken out, which leaves the HDR10 base, because direct playing them froze the picture after a couple of minutes.
  - Profile 5 has no base layer to fall back on, so it needs a panel that decodes Dolby Vision, or the server converts it.
- **Dolby Vision in MKV on LG** only direct plays on webOS 25. Older sets don't show Dolby Vision from an MKV, so on webOS 24 and earlier the server remuxes the file instead. A remux copies the video without converting it, and it's what lets a Dolby Vision LG show the picture in Dolby Vision.
- **Dolby Vision profile 8.1 direct plays on Emby too.** Moonfin reads the Dolby Vision profile Emby reports, so these files get the same treatment as on Jellyfin.
- **AAC 5.1 direct plays on Tizen 5.x** instead of being forced to transcode. The 5.1 restriction only applies inside HLS TS streams, where older decoders crash on it.
- **FLAC** direct plays inside MP4 and MKV video containers on webOS 5 and up, at up to 8 channels. On Tizen, FLAC is excluded from video containers and transcodes instead.
- **ALAC** transcodes on Tizen, with m4a and m4b constrained to AAC.
- On webOS, transcodes fall back from HEVC to H264 when the server disallows HEVC encoding.
- On AV1-capable Samsungs, transcodes no longer demand an AV1 encode, and an AV1 file with a burned in subtitle is encoded to H.264.
- **AV1 on Tizen 5.5** is only claimed by 2020 and later UHD models. 2018 and 2019 sets updated to 5.5 have no AV1 decoder, so the server transcodes AV1 for them. Tizen 6 and newer claim it as before. When a set turns an AV1 file down anyway, the server converts the video.
- **Opus in videos on Samsung sets older than Tizen 6.5** is converted by the server, since the TV's player goes silent a few seconds in.
- **E-AC3 on Samsung sets older than Tizen 6** plays silently when the server copies it into a stream, so a remux asks for AC3 there.
- **HEVC above Level 5.1 on LG** direct plays or remuxes on 4K sets that report Level 6.1 decoding.
- **Transcode Audio Codecs**, under Settings > Playback > Audio, has the server convert the audio codecs you pick while the video plays untouched. Only codecs this TV's transcode can turn into something else are offered, music still direct plays, and Live TV keeps copying.
- **A file LG refuses to direct play** falls back to a transcode within about a second.
- The Tizen AVPlay pipeline was rebuilt in 2.7.0: buffering is tuned, seeks are serialized, suspend and restore report the playback session properly, track selection timing is fixed, and a display rect fix means the zoom and crop modes work.

</details>

## Audio

Moonfin can send DTS, DTS-HD, and Dolby TrueHD untouched (bitstreamed) to a capable receiver, so lossless tracks stay lossless. LG TVs can't do this for TrueHD unless they're rooted and changed to allow it, see the details below.

<details>
<summary><b>Advanced:</b> passthrough details</summary>

- Passthrough capability is rechecked live when you switch audio outputs, so plugging in a receiver mid-session is handled.
- **Experimental TrueHD Attempt** on Samsung, under Settings > Playback > Audio while passthrough is on, offers TrueHD to the receiver. It's meant for eARC receivers only.
- On Xbox, see the [Xbox](#xbox) section above.
- **TrueHD on LG.** webOS only sends TrueHD to a receiver when it comes from a device on one of the TV's HDMI inputs, never from an app, and LG's format lists leave it out entirely. Moonfin plays another track in the same language when the file has one the TV can play, and otherwise the server converts the TrueHD track. Atmos still reaches the receiver from Dolby Digital Plus (E-AC3) Atmos tracks. For TrueHD Atmos, use an external player on one of the TV's HDMI inputs. The exception is a rooted TV that was changed to pass TrueHD through, for example with dts_restore_plus. On one of those, turn on **Experimental TrueHD Attempt** under Settings > Playback > Audio. It needs a receiver on eARC and the TV's Digital Sound Output set to Pass Through, and it only covers MKV files.
- **DTS on LG** is only offered when the TV says it plays it. webOS 23 and newer sets that hide what they're connected to used to get DTS with no sound, and now the server converts it for them. 2020 and 2021 sets (webOS 5 and 6) have no DTS at all, so it's converted there too.
- **5.1 music in m4a files on LG** goes to your receiver untouched when the TV supports Dolby Digital Plus (E-AC3).
- Passthrough is **experimental on webOS**.

</details>

## Subtitles

- **PGS image subtitles** are drawn on the TV rather than burned into the video by the server. On LG, PGS embedded in a direct played MKV is read straight from the file as it plays, so it doesn't wait for the server to pull the track out first.
- **Styled ASS and SSA subtitles** rendered through libass, including embedded fonts.
- Subtitles can be searched for and downloaded from inside the app.
- Audio and subtitle tracks can be chosen before playback starts, and both picks are remembered for that title and for the rest of a series.
- **Dual subtitles.** With **Secondary Subtitles** on under Settings > Playback > Subtitles, a second SRT or WebVTT track stacks above the first, with its own size, offset and color.
- **Prefer text subtitles** and **Prefer external subtitles** rank SRT and VTT above picture subtitles, and files next to the video above embedded tracks. A forced track never outranks a full one.
- **Japanese text subtitles** are drawn in a bundled Noto Sans JP, so kanji keep their Japanese forms on LG TVs, whose own fallback font is a Chinese one.

<details>
<summary><b>Advanced:</b> subtitle details</summary>

- **Embedded PGS on LG.** webOS doesn't let the app see bitmap subtitle tracks inside a file, so during direct play of an MKV, Moonfin reads the PGS track itself from the file the TV is already streaming, a little ahead of the playhead, using the file's cue index. It falls back to a copy the server extracts (a `.sup` file) when the MKV has no usable cue index, the track uses a compression Moonfin can't unpack, the server doesn't answer range requests, or the TV's browser is too old to stream the file this way (webOS 3). Transcodes and other containers always use the server's copy. The server has to read the whole file to make that copy, so on a large remux the first subtitle can take a while to show up.
- **Embedded PGS on Samsung** goes to the TV's own player during direct play. External PGS files, and PGS during a transcode, are drawn by Moonfin from the server's copy.
- **Embedded SRT on LG.** With **Read embedded text subtitles from the file** on (LG only, off by default, under Settings > Playback > Subtitles > Subtitle Rendering), SRT tracks inside an MKV are read from the file itself, so they show without waiting for the server to extract them. That works on servers that can't extract at all, too.
- **Embedded text subtitles on Samsung.** When the server can't pull a text track out of the file, the TV's own player draws it from the video instead.
- **Wait for ASS/SSA subtitles** (LG only, off by default) is under Settings > Playback > Subtitles, and only shows while **ASS/SSA Direct Play** is on. Styled subtitles take a few seconds to load on a slow TV, and without this the video starts right away and the subtitles join once they're ready, which can skip the first lines. With it on, the video waits up to 15 seconds for them.
- **DVD and DVB bitmap subtitles** (dvdsub and dvbsub) are burned in by the server on Samsung, LG and Fire TV, since there's no client renderer for them. On Xbox the console player draws them itself.
- **A separate subtitle style for HDR playback**, with its own size, color, position, opacity, shadow, and background, since white subtitles read far brighter in HDR than in SDR. A transcode counts as SDR, because that's how it reaches the screen.
- Remembered track picks are matched by what the track is rather than its position in the list, so they survive the tracks being reordered.

</details>

## Plex servers

Plex servers play through the same pipelines. Moonfin asks Plex for direct play or a transcode based on the same device profile it builds for Jellyfin, and Plex makes those calls itself. Embedded and external subtitles work, with picture subtitles the TV can't draw burned in, and so do trickplay, theme music and the connection speed test.

## Silo servers

Silo plans each stream itself. LG and Samsung TVs report their panel's HDR to Silo, so it stops tone mapping HDR and Dolby Vision down to SDR. On LG, Silo's copies play through hls.js, which keeps Dolby Vision, starts in the right spot and stays seekable. A remux that starts partway in keeps the title's own timeline, so seeking past what's ready asks Silo for a new stream from there. A stream that loses its connection reconnects for about two minutes.

## Device support

| Platform | Supported versions |
|---|---|
| Samsung (Tizen) | 2017 models (Tizen 3.0) through the latest |
| LG (webOS) | 2016 models (webOS 3.0) and newer |
| Fire TV (Vega OS) | Fire TV sticks on Vega OS, the Fire TV Stick 4K Select and newer |
| Xbox | Xbox One, One S, One X, Series S and Series X |

Each Samsung and LG package carries two builds of the app, a modern one for Tizen 7 or webOS 23 and newer, and an ES5 one for older sets, and the TV runs the one its browser engine suits. See [Installation and Sideloading](Installation-and-Sideloading) for which file to pick.

<details>
<summary><b>Advanced:</b> old webOS TVs and modern certificates</summary>

Old webOS TVs that can't validate modern Let's Encrypt certificates reach those servers through a bundled TLS fallback service with an up-to-date CA bundle, and there is an opt-in Allow Untrusted Certificates setting. Video streams still go through the WebView stack.

Moonfin is compatible with Jellyfin 12, using the newer `ApiKey` authentication parameter, with `api_key` kept for Emby.

</details>

## Player controls

Player controls are built for remote navigation rather than adapted from a pointer interface, and the TV's media keys (play, pause, fast-forward, rewind, stop) drive playback directly.

There is deliberately no playback speed control. These TVs hand the playback rate to a native pipeline that can't stretch audio and drops it instead, so every speed other than 1x played silent.

## SyncPlay and Watch Parties

SyncPlay uses NTP-style clock sync against the server plus continuous drift correction, so watch-together sessions stay in step. A TV that falls behind catches up by skipping to the group's position. It never speeds up or slows down to close the gap, because changing the playback rate froze the picture on these TVs.

Watch Parties keep TVs in step the same way, against the room's clock on the Moonbase plugin, and never change the playback rate either. A TV that falls behind seeks to where the room is. A Samsung TV's seek lands on the next keyframe, which can be seconds past the spot, so a Samsung TV that ends up ahead of the room holds back by the gap instead of seeking back. LG TVs seek to the exact spot. On Silo the room is Silo's own Watch Party, and LG TVs learn how long they take to start so they stay in step.
