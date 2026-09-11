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

Both handle hardware decoding for H.264, HEVC, HDR10, HLG, and Dolby Vision where the TV supports it.

## Direct play and fallback

Moonfin tries the cheapest path first and falls back only when it has to:

1. **Direct play** the original file when the TV can decode it.
2. **Native transcode** through the server when it can't.
3. **hls.js** as a final fallback.

Moonfin builds an accurate per-TV codec profile from what the device actually reports it can play. That means more content direct plays and less server CPU is spent on transcodes.

<details>
<summary><b>Advanced:</b> codec notes</summary>

- **MPEG2** direct plays on Tizen, so DVD rips play without a transcode.
- **HEVC in TS containers** direct plays only on Tizen 6 and newer.
- **Dual layer Dolby Vision** falls back to HDR10 direct play on Tizen.
- **Bare Dolby Vision files direct play on HDR10 Samsung sets.** The server reports a plain Dolby Vision range when it can't tell which base layer a file uses, and these panels play the HEVC base layer, so they no longer transcode.
- **AAC 5.1 direct plays on Tizen 5.x** instead of being forced to transcode. The 5.1 restriction only applies inside HLS TS streams, where older decoders crash on it.
- **FLAC** direct plays inside MP4 and MKV video containers on webOS 5 and up, at up to 8 channels. On Tizen, FLAC is excluded from video containers and transcodes instead.
- **ALAC** transcodes on Tizen, with m4a and m4b constrained to AAC.
- On webOS, transcodes fall back from HEVC to H264 when the server disallows HEVC encoding.
- On AV1-capable Samsungs, transcodes no longer demand an AV1 encode.
- The Tizen AVPlay pipeline was rebuilt in 2.7.0: buffering is tuned, seeks are serialized, suspend and restore report the playback session properly, track selection timing is fixed, and a display rect fix means the zoom and crop modes work.

</details>

## Audio

Moonfin can send DTS, DTS-HD, and Dolby TrueHD untouched (bitstreamed) to a capable receiver, so lossless tracks stay lossless.

<details>
<summary><b>Advanced:</b> passthrough details</summary>

- Passthrough capability is rechecked live when you switch audio outputs, so plugging in a receiver mid-session is handled.
- **TrueHD with Atmos bitstreams to an ARC or eARC receiver on webOS** rather than being remuxed down to E-AC3. Receiver detection reads the documented settings service and recognizes eARC, and there is a **Force TrueHD and Atmos Passthrough** setting for sets that misreport what they are connected to.
- Passthrough is **experimental on webOS**.

</details>

## Subtitles

- **PGS image subtitles** rendered client-side.
- **Styled ASS and SSA subtitles** rendered through libass, including embedded fonts.
- Subtitles can be searched for and downloaded from inside the app.
- Audio and subtitle tracks can be chosen before playback starts, and both picks are remembered for the rest of a series.

<details>
<summary><b>Advanced:</b> subtitle details</summary>

- **DVD and DVB bitmap subtitles** (dvdsub and dvbsub) are burned in by the server on both platforms, since there's no client renderer for them.
- **A separate subtitle style for HDR playback**, with its own size, color, position, opacity, shadow, and background, since white subtitles read far brighter in HDR than in SDR. A transcode counts as SDR, because that's how it reaches the screen.
- Remembered track picks are matched by what the track is rather than its position in the list, so they survive the tracks being reordered.

</details>

## Device support

| Platform | Supported versions |
|---|---|
| Samsung (Tizen) | 2016 models (Tizen 2.4) through the latest |
| LG (webOS) | 2016 models (webOS 3.0) and newer |

Tizen 2.4 sets use the **Legacy** build, which has no Smart Hub Preview. See [Installation and Sideloading](Installation-and-Sideloading) for which file to pick.

<details>
<summary><b>Advanced:</b> old webOS TVs and modern certificates</summary>

Old webOS TVs that can't validate modern Let's Encrypt certificates reach those servers through a bundled TLS fallback service with an up-to-date CA bundle, and there is an opt-in Allow Untrusted Certificates setting. Video streams still go through the WebView stack.

Moonfin is compatible with Jellyfin 12, using the newer `ApiKey` authentication parameter, with `api_key` kept for Emby.

</details>

## Player controls

Player controls are built for remote navigation rather than adapted from a pointer interface, and the TV's media keys (play, pause, fast-forward, rewind, stop) drive playback directly.

There is deliberately no playback speed control. These TVs hand the playback rate to a native pipeline that can't stretch audio and drops it instead, so every speed other than 1x played silent.

## SyncPlay

SyncPlay uses NTP-style clock sync against the server plus continuous drift correction, so watch-together sessions stay in step.
