---
title: "Two ways to download a video with XDM"
short_title: Two ways to download video
order: 6.5
kicker: Video
description: "XDM downloads videos in two ways: from the browser while the video plays, or from the page link pasted into Video download. Learn which one to use."
lead: "Catch the video while it plays in your browser, or paste the page link into XDM. Both save one ready-to-play file, and when one finds nothing, the other often works."
applies: XDM 9
related:
  - /guide/video-playlists-and-subtitles/
  - /guide/download-streaming-video/
  - /guide/download-hls-dash-stream/
  - /help/video-not-detected/
howto:
  - "From the browser: open the page, play the video, click the XDM icon in the toolbar and pick a quality."
  - "From a link: copy the page address, click + in XDM, choose Video download, paste the address and click Get formats."
  - "Pick a quality and confirm; XDM downloads and merges the video."
---

<div class="callout callout--warn">
<p class="callout-title">Download responsibly</p>
<p>Only download videos you have the right to save: your own uploads, content with a download-friendly
license, or videos the site's terms allow you to keep. XDM does not bypass DRM.</p>
</div>

<div class="callout callout--tip">
<p class="callout-title">The extension didn't find the video? Use XDM's Video download</p>
<p>The two ways work independently. If the browser extension shows nothing for a page, copy the page
address and paste it into <span class="ui">+ → Video download</span> in XDM (<a href="#2-from-a-link">way 2</a>).
It reads the page itself, so it often finds videos the extension can't see, and the other way round.</p>
</div>

## 1. From the browser

The XDM [browser extension](/guide/browser-extension/) watches the streams a page's player loads.

<ol class="steps-list">
  <li><strong>Open the page and press play.</strong> Let it play for a few seconds.</li>
  <li><strong>Click the XDM icon</strong> in the browser toolbar. Its badge shows how many videos were found.</li>
  <li><strong>Pick a quality</strong> and confirm in XDM.</li>
</ol>

The video is fetched the way your browser fetched it, with your sign-in, so this works for pages you need to
be logged in to. See [Download videos from websites](/guide/download-streaming-video/) for the details.

## 2. From a link

No extension needed: give XDM the address of the page with the video.

<ol class="steps-list">
  <li><strong>Copy the page address</strong> from the browser's address bar (or a share button).</li>
  <li><strong>In XDM, click <span class="ui">+</span></strong> and choose <span class="ui">Video download</span>.</li>
  <li><strong>Paste the address</strong> and click <span class="ui">Get formats</span>.</li>
  <li><strong>Pick a quality</strong> and click <span class="ui">Download</span>.</li>
</ol>

Video download uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) to read the page. The first time, XDM offers to
install yt-dlp (and deno, which yt-dlp needs) from their official GitHub releases into its own tools folder;
you can also point it at copies you installed yourself. XDM checks them for updates when you open the dialog.
A link to a playlist lists its videos, so you can download several at once, and the
<span class="ui">Subtitles</span> tab saves subtitles in the language you choose. See
[playlists and subtitles](/guide/video-playlists-and-subtitles/).

## Which one should I use?

| | From the browser | From a link |
|---|---|---|
| Needs | The browser extension | yt-dlp (XDM installs it) |
| Pages you must be signed in to | Yes, uses your browser session | Usually not: no browser cookies are used |
| Video is not detected in the browser | — | Try this |
| Playlists | One video at a time | [Whole playlist](/guide/video-playlists-and-subtitles/) |
| Subtitles | Subtitle tracks the page loads | [Any language the video has](/guide/video-playlists-and-subtitles/#download-subtitles), uploaded or auto-generated |
| You only have a link, not a browser open | — | Yes |

**If one way finds nothing, try the other.** Most often that means: the extension shows no video, so paste the
page link into <span class="ui">Video download</span>. Still stuck? See [video not detected](/help/video-not-detected/).
