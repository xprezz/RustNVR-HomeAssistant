# RustNVR Proxy

Displays the RustNVR interface inside Home Assistant (the "RustNVR" sidebar
panel) without opening an extra port: Home Assistant authenticates access
(ingress) and the app proxies requests to your RustNVR server.

Requires RustNVR **2026.11.08 or newer**: earlier versions cannot be served
behind Home Assistant ingress.

## Configuration

| Option   | Value                                                                       |
| -------- | --------------------------------------------------------------------------- |
| `server` | Address of RustNVR as seen from Home Assistant, without a path: `http://192.168.1.10:8080` (or `https://…` if RustNVR serves HTTPS directly). |
| `page`   | Page opened by the panel: `overview` (default), `wall` (video wall), `events`, `images`, or `playback`. With `overview`, each browser follows its own home page (RustNVR Settings → General, from 2026.11.09). |
| `users`  | Optional: Home Assistant usernames allowed to open the panel, including administrators (see below). |

Start the app, then enable "Show in sidebar".

## Who can see the panel

Since version 1.1.0, the panel appears for all Home Assistant accounts,
administrators and non-administrators alike. What each user can do depends on
their **RustNVR** account: give a "viewer" account to anyone who should only
watch (live view, recordings, events, without changing settings).

- **Without `users`**, the app only opens the interface if RustNVR requires a
  login. If RustNVR has no accounts, the panel shows a page explaining this—
  otherwise any Home Assistant user could change everything in RustNVR. Create
  an administrator account by opening RustNVR directly at its address. The app
  rechecks every 30 seconds.
- **With `users`**, only those Home Assistant accounts are allowed (use their
  username, not display name), even if RustNVR has no accounts. Remember to
  include administrators as well. A denied user sees their username on the
  access-denied page so you can copy it into `users`.

## Login

If accounts are configured in RustNVR, sign in once inside the panel: your
session is kept just like in a normal browser.

Failed login attempts temporarily block the source IP address. So that the
user's address is tracked rather than all of Home Assistant, declare Home
Assistant as a trusted proxy in RustNVR (`config.toml`):

```toml
[web]
trusted_proxies = ["192.168.1.5", "172.30.32.0/23"]   # Home Assistant IP and internal add-on network
```

## Troubleshooting

- **Blank page or "502"**: RustNVR is unreachable from Home Assistant; check
  `server` (see the app log).
- **"... will not allow displaying the page if it is embedded by another site"**
  (or "refused to connect"): RustNVR serves HTTPS directly and `server` starts
  with `http://`. It redirects the browser to its direct address, which refuses
  to be framed. Change `server` to `https://…` and restart the app.
- **RustNVR page loads but video is missing**: live view uses a WebSocket; any
  reverse proxy in front of Home Assistant must forward WebSockets (which Home
  Assistant itself also requires).
- **Stays on the login page with no error message**: the browser rejected the
  session cookie. This happened with an HTTPS RustNVR (`https://…`) behind an
  HTTP Home Assistant (`http://`); fixed in 2026.11.08. A leftover
  `rustnvr_session` cookie from a direct HTTPS visit to the same host can also
  interfere: clear cookies for your Home Assistant site.
- **"cross-origin request refused"**: a reverse proxy in front of Home
  Assistant must forward the original `Host` header (or `X-Forwarded-Host`).
