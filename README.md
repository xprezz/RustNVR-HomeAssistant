# RustNVR · Home Assistant Apps

Home Assistant apps for [RustNVR](https://github.com/xprezz/RustNVR),
the lightweight video recorder for RTSP cameras.

| App | Who it is for |
| --- | --- |
| **[RustNVR](rustnvr/)** (BETA) | RustNVR runs **inside** Home Assistant OS (mini-PC, NUC, VM, Raspberry Pi 4 or 5). Interface in the sidebar, recordings in Media, MQTT connected to Mosquitto. |
| **[RustNVR Proxy](rustnvr-proxy/)** | RustNVR runs **elsewhere** (Docker, Proxmox, Debian): the app displays its interface in the sidebar. |

## Install

Go to Settings → **Apps** → **App store** → ⋮ → **Repositories**, and add:

```
https://github.com/xprezz/RustNVR-HomeAssistant
```

Then install the desired app. Full guide:
[RustNVR wiki](https://github.com/xprezz/RustNVR/wiki/EN-Home-Assistant).

Help and feedback: [Discord](https://discord.gg/6aDKTM6pXY) or
[issues](https://github.com/xprezz/RustNVR-HomeAssistant/issues).

License: [PolyForm Noncommercial 1.0.0](LICENSE), same as RustNVR.
