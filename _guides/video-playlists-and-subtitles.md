---
title: "Download video playlists and subtitles with XDM"
short_title: Playlists & subtitles
order: 6.6
kicker: Video
description: "Download a whole video playlist with XDM: pick the videos, a quality for all of them or one per video, a subfolder and numbered file names. Save subtitles in any language, uploaded or auto-generated, as SRT."
lead: "Paste a playlist link into Video download to save many videos at once, and add subtitles for one video or for the whole list."
applies: XDM 9.0.13 or later
related:
  - /guide/video-download-ways/
  - /guide/download-streaming-video/
  - /help/video-not-detected/
howto:
  - "Copy the playlist's address, click + in XDM, choose Video download, paste the address and click Get formats."
  - "Tick the videos you want and choose a default quality and container."
  - "Optionally choose a format of its own for any video with its Format button."
  - "Click Download to add the videos to the download list."
  - "Open the Subtitles tab to save subtitles for one video or for every video."
---

<div class="callout callout--warn">
<p class="callout-title">Download responsibly</p>
<p>Only download videos and subtitles you have the right to save: your own uploads, content with a
download-friendly license, or content the site's terms allow you to keep. XDM does not bypass DRM.</p>
</div>

Playlists and subtitles are part of XDM's [Video download](/guide/video-download-ways/#2-from-a-link), the way
that works from a page link. Open it with <span class="ui">+ → Video download</span> in XDM's main window.

## Download a playlist

<ol class="steps-list">
  <li><strong>Copy the playlist's address</strong> from the browser's address bar or the site's share button.</li>
  <li><strong>Paste it into <span class="ui">Video download</span></strong> and click <span class="ui">Get formats</span>.
      XDM reads the list; a long playlist can take a moment.</li>
  <li><strong>Tick the videos you want.</strong> Click a row to tick it, or use <span class="ui">Select all</span>.
      Type in <span class="ui">Filter by title</span> to find videos in a long list.</li>
  <li><strong>Choose the default format</strong> under the list (see below).</li>
  <li><strong>Click <span class="ui">Download</span></strong> (it shows how many videos you ticked). Each video is added
      to the download list in playlist order, and your queue settings decide how many run at once.</li>
</ol>

While you choose, XDM reads each ticked video in the background and shows its size. The status line adds them
up, for example <em>12 of 12 selected · 1.8 GB</em>. <span class="ui">Download</span> is ready once every ticked
video has been read.

### One quality for all, or a format per video

- **<span class="ui">Default quality</span>** applies to every video without a format of its own:
  <em>Best</em>, a resolution from 2160p down to 240p, or <em>Audio only</em> at a chosen bitrate.
  If a video doesn't have that exact quality, XDM takes the closest one below it.
- **<span class="ui">Default container</span>**: MP4, MKV or Any for video; M4A, Opus or Any for audio only.
- **A format of its own:** each row has a <span class="ui">Format</span> button, for example
  <em>1080p · MP4 · 50.0 MB ›</em>. Click it to pick the video and audio streams, the container and the file
  name for that one video. Use the ▲ ▼ buttons to move to the previous or next video.
  <span class="ui">Use default format</span> undoes it.

### Folder and file names

- **<span class="ui">Subfolder named after the playlist</span>** (on by default) keeps the videos together in one
  folder inside your download folder.
- **<span class="ui">Number the files (01 - title)</span>** keeps them in playlist order in any file browser.

### Videos you can't tick

Some rows are greyed out with the reason: <em>Needs sign-in</em>, <em>Live</em>, <em>Not available</em>, or
<em>Playlist</em> for a list inside the list. Video download doesn't use your browser's sign-in. For videos you
must be signed in to watch, play them in the browser and use the [extension](/guide/download-streaming-video/)
instead.

<div class="callout callout--tip">
<p class="callout-title">Only want one video from the playlist?</p>
<p>If the link points to a single video that is part of a playlist, XDM says so above the list. Click
<span class="ui">Only this video</span> to go straight to that video's formats.</p>
</div>

## Download subtitles

When a video has subtitles, the Video download window shows a <span class="ui">Subtitles</span> tab next to the
video (or videos) tab. It works for a single video and for a playlist.

<ol class="steps-list">
  <li><strong>Open the <span class="ui">Subtitles</span> tab.</strong> Subtitles are grouped by video and language.
      For a playlist, each video's subtitles are read when you open its group.</li>
  <li><strong>Find a language.</strong> Type in <span class="ui">Filter languages or videos</span>. Each subtitle is
      marked <em>Uploaded</em> (made by the video's owner), <em>Auto-generated</em> or <em>Auto-translated</em>.
      Turn on <span class="ui">Show all auto-generated</span> to see every machine-made language.</li>
  <li><strong>Click <span class="ui">Download</span></strong> on the subtitle you want. It changes to
      <em>Saved</em> when the file is done; the window stays open so you can pick more.</li>
</ol>

Each subtitle is saved next to its video, with the same name as the video file, so media players load it
automatically. It also appears in XDM's download list.

### Subtitles for a whole playlist

Choose a <span class="ui">Language to download for every video</span>, then click
<span class="ui">Download for N videos</span>. Tick <span class="ui">Auto-generated if none uploaded</span> to
fall back to a machine-made subtitle when a video has no uploaded one in that language. XDM reports how many
were saved and how many videos don't have that language.

<div class="callout callout--tip">
<p class="callout-title">Save as SRT</p>
<p><span class="ui">Save as SRT</span> is on by default; keep it on. SRT plays in almost every player and TV; some other subtitle
formats only work in a few players.</p>
</div>

<div class="callout">
<p class="callout-title">Added the videos first?</p>
<p>After you click <span class="ui">Download</span> on a playlist, the window stays open, so you can still add
subtitles on the <span class="ui">Subtitles</span> tab.</p>
</div>

## Subtitles from the browser

The [browser extension](/guide/download-streaming-video/) can find subtitles too:

- **Subtitle tracks of a stream:** when a video stream comes with subtitles, XDM's download window has a
  <span class="ui">Subtitles</span> list. Pick a language and it is saved beside the video.
  <span class="ui">Save as SRT (plays in more players)</span> converts it.
- **Subtitle files a page loads** (WebVTT, SRT, TTML) are listed next to the page's videos, marked
  <em>Subtitle</em>. This is on by default; turn it off with
  <span class="ui">Settings → Browser → Detect subtitle files</span>.
