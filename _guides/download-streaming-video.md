---
title: "How to download videos from websites with XDM"
short_title: Download videos
order: 6
kicker: Video
description: "Save streaming videos from websites with Xtreme Download Manager: detect videos while they play, choose quality and format, download HLS and DASH streams with audio merged automatically."
lead: "Play a video, click the XDM icon, pick a quality. XDM downloads the stream and saves one ready-to-play file."
applies: XDM 9 with the browser extension
related:
  - /guide/video-download-ways/
  - /guide/video-playlists-and-subtitles/
  - /guide/download-hls-dash-stream/
  - /help/video-not-detected/
  - /help/errors/video-merge-failed/
howto:
  - "Install the XDM browser extension and keep XDM running."
  - "Open the web page and start playing the video."
  - "Click the XDM icon in the browser toolbar; the detected video appears in the list."
  - "Choose the quality you want (use More formats for the full list)."
  - "Confirm in XDM's download window; XDM downloads and merges the video."
---

<div class="callout callout--warn">
<p class="callout-title">Download responsibly</p>
<p>Only download videos you have the right to save: your own uploads, content with a download-friendly
license, or videos the site's terms allow you to keep. XDM does not bypass DRM.</p>
</div>

<div class="callout callout--tip">
<p class="callout-title">Two ways to download a video</p>
<p>XDM can catch a video in the browser (this page), or download it from the page link with
<span class="ui">+ → Video download</span> in XDM's main window. If the extension doesn't detect a video,
<a href="#download-a-video-from-xdms-main-window">try Video download</a> before anything else. See
<a href="/guide/video-download-ways/">two ways to download a video</a>.</p>
</div>

## How video detection works

Websites rarely play a video as a single file. Most use **adaptive streaming** (HLS or DASH): the video
is cut into small segments, with several quality levels, and audio often in a separate stream. The XDM
extension watches which streams the page's player loads and lists them. When you choose one, XDM downloads
all the segments in parallel and **combines video and audio into a single file**, with no extra tools
required.

## Step by step

<ol class="steps-list">
  <li><strong>Check the setup.</strong> XDM is running and the <a href="/guide/browser-extension/">extension</a> is
      installed and pinned.</li>
  <li><strong>Open the page and press play.</strong> Let the video play for a few seconds so the player loads its
      streams.</li>
  <li><strong>Click the XDM icon</strong> in the browser toolbar. Its badge shows how many videos were found.</li>
  <li><strong>Pick a format.</strong> The list shows the video's name and quality. Click
      <span class="ui">More formats</span> to see every quality the site offers.</li>
  <li><strong>Confirm in XDM.</strong> Check the name and folder, then click <span class="ui">Download</span>.</li>
</ol>

<figure>
  <img src="/assets/img/shots/video-popup.webp" alt="XDM extension popup listing detected videos" width="650" height="650" loading="lazy">
  <figcaption>The extension lists every video stream the page played.</figcaption>
</figure>

## Getting the quality you want

- Many players start in low quality and switch up. If a quality is missing, **select it in the
  website's player** (the gear icon). The extension then picks up that stream too.
- Seeking or replaying the video also helps the player load more formats.
- Very short clips are ignored on purpose (ads, previews). Lower <span class="ui">Settings → Browser → Only
  detect videos larger than</span> if a short video doesn't show up.

## Audio, subtitles and file format

- When a site streams audio separately, XDM downloads both and merges them. You get one file with sound.
- The output is a standard container (usually MP4) that plays in any media player.
- **Subtitles:** when a stream comes with subtitle tracks, pick one in the <span class="ui">Subtitles</span> list
  of XDM's download window; it is saved beside the video (as SRT if you keep
  <span class="ui">Save as SRT</span> ticked). Subtitle files a page loads are listed next to its videos.
  See [playlists and subtitles](/guide/video-playlists-and-subtitles/#subtitles-from-the-browser).

## Download a video from XDM's main window

You can also start a video download in XDM itself, without the browser: give it the address of the page
with the video.

<ol class="steps-list">
  <li><strong>Copy the page address</strong> from the browser's address bar or the site's share button.</li>
  <li><strong>In XDM's main window, click <span class="ui">+</span></strong> and choose
      <span class="ui">Video download</span>.</li>
  <li><strong>Paste the address</strong> into <span class="ui">Page URL</span> and click
      <span class="ui">Get formats</span>.</li>
  <li><strong>Pick a quality</strong> and click <span class="ui">Download</span>.</li>
</ol>

A link to a playlist lists all its videos, so you can download several at once (see
[playlists and subtitles](/guide/video-playlists-and-subtitles/)). XDM merges video and audio
into one file, the same as for videos caught in the browser. See
[two ways to download a video](/guide/video-download-ways/) to choose between the two.

## No “Download video” option?

First, **try XDM's own [Video download](#download-a-video-from-xdms-main-window)** with the page link:
it doesn't depend on the extension seeing the stream. If that doesn't work either, see
[video not detected](/help/video-not-detected/). Common reasons: the extension can't access the
site, the video is too short, or the site uses DRM. You can also load a stream address by hand (see
[Download HLS and DASH streams](/guide/download-hls-dash-stream/)).
