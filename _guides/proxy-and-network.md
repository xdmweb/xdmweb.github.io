---
title: "Proxy, timeouts and network settings in XDM"
short_title: Proxy & network
order: 13
kicker: Settings & setup
description: "Configure XDM to work behind an HTTP or SOCKS proxy, learn why XDM never saves the proxy password, set read timeouts for slow networks, and understand the certificate-checking option."
lead: "XDM connects directly by default. Use these settings on networks with a proxy, or when connections stall."
applies: XDM 9
related:
  - /help/errors/network-error/
  - /help/errors/tls-error/
  - /guide/speed-up-downloads/
---

## Proxy

Open <span class="ui">Settings → Network</span>. Under <em>Proxy</em>, choose how XDM connects:

<figure>
  <img src="/assets/img/shots/settings-network.webp" alt="XDM Network settings with proxy options, read timeout and certificate check" width="1000" height="700" loading="lazy">
</figure>

| Option | Use when |
|---|---|
| **No Proxy** | Home networks and most connections (default). |
| **HTTP Proxy** | Your company, school or ISP requires a web proxy. |
| **Socks Proxy** | You use a SOCKS proxy, e.g. an SSH tunnel (`ssh -D`) or a privacy proxy. |

Enter the proxy **Host** and **Port**, plus a **Username** and **Password** if the proxy needs a login. If
the proxy asks for credentials during a download, XDM prompts for them.

<div class="callout callout--tip">
<p class="callout-title">Find your browser's proxy</p>
<p>If the browser works but XDM can't connect, copy the proxy settings from your system's network settings
(Windows: <em>Settings → Network &amp; internet → Proxy</em>; macOS: <em>System Settings → Network → Details →
Proxies</em>).</p>
</div>

### Why XDM doesn't save the proxy password

XDM remembers the proxy host, port and user name, but **never writes the proxy password to disk**. It keeps
the password in memory only, until you quit XDM.

- **XDM's settings file is plain text.** It lives in your user folder, where backups, cloud sync and other
  programs can read it. A password saved there could be read by anything that can read your files.
- **Proxy passwords are often important logins.** On a work or school network, the proxy password is
  usually the same as your network or email password.

What this means for you:

<ol class="steps-list">
  <li><strong>After you start XDM</strong>, the <span class="ui">Password</span> field in
      <span class="ui">Settings → Network</span> is empty again. That is expected; your other proxy settings are kept.</li>
  <li><strong>The first time the proxy asks for a login</strong>, XDM shows a prompt. Enter the password there.</li>
  <li><strong>XDM reuses it</strong> for every download until you quit, so you are asked once per session,
      not once per download.</li>
</ol>

<div class="callout callout--tip">
<p class="callout-title">Prompted again during the same session?</p>
<p>XDM only asks again when the proxy refuses the password it has. Check the user name and password, and
whether your password changed.</p>
</div>

## Timeouts

<span class="ui">Read timeout</span> is how long XDM waits for data on a connection before it gives up on it
and retries. On slow, mobile or satellite links, raise it to avoid needless reconnects. The number of
retries is set in <span class="ui">Settings → Downloads → Retries on failure</span>.

## Security: certificate checks

XDM verifies HTTPS certificates like your browser does. The
<span class="ui">Ignore certificate errors</span> switch turns this off for every download. Only use it
temporarily, on a network you trust. See [TLS connection error](/help/errors/tls-error/) for safer fixes.

## Website logins

If a site asks for a user name and password (HTTP authentication), XDM shows an *Authorization required*
prompt and uses the details for that download.
