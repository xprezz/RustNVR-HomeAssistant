# RustNVR

**BETA**: first public release of this app; please report any issues on
[Discord](https://discord.gg/6aDKTM6pXY) or in the repository issues.

RustNVR runs inside Home Assistant and its interface opens in the sidebar
("RustNVR" panel). Videos are recorded directly as sent by the camera, without
re-encoding: low CPU usage, even on a mini-PC.

Supported on mini-PCs, NUCs, or VMs (x86-64), as well as Raspberry Pi 4 or 5
(ARM 64-bit). On a Raspberry Pi, record to a USB drive or NAS rather than the
SD card, and pick a lightweight object detection model (YOLOX-nano or YOLOX-s).

If RustNVR is already running on another machine (Docker, Proxmox), do not
install this app: use **RustNVR Proxy** instead to display its interface in
Home Assistant.

## Getting started

1. Open the **Configuration** tab, set a password for the RustNVR **admin**
   account (at least 8 characters), and save.
2. Start the app and enable **Show in sidebar**.
3. Open the **RustNVR** panel, sign in with `admin` and your password, and add
   your cameras (Cameras → Add, or "Scan network").

Everyone who opens the panel signs into RustNVR with their own account: create
"viewer" accounts (Settings → Accounts) for users who should only watch.

## Where files are stored

| What | Where |
| --- | --- |
| Recordings | `/media/rustnvr` (Home Assistant "Media" folder) |
| Database, thumbnails, clips | Inside the app (`/data/rustnvr`, included in app backups) |
| Configuration (`config.toml`, settings made in the UI) | The app's config folder, `/addon_configs/<…>_rustnvr` |

Recordings are **not** included in Home Assistant backups (they live in
`/media`). To record to a NAS: add it in Home Assistant (Settings → System →
Storage → Network storage, usage "Media"), then choose its `/media/<name>`
folder as a destination in RustNVR (Settings → Storage).

## MQTT

Configured in the app's **Configuration** tab (not in RustNVR's Settings →
MQTT: the app rewrites it on every start).

| Option | Value |
| --- | --- |
| `mqtt_enabled` | Enables (default) or disables MQTT. |
| `mqtt_host` | Leave empty to use **Home Assistant's Mosquitto** broker with credentials supplied automatically. Otherwise, enter another broker's address. |
| `mqtt_port`, `mqtt_username`, `mqtt_password` | Only used for a custom broker. |
| `mqtt_client_id` | `rustnvr-ha` by default. Must be unique on the broker: another RustNVR typically uses `rustnvr`, and two clients with the same ID will repeatedly disconnect each other. |
| `mqtt_topic_prefix` | `rustnvr-ha` by default: topics under `rustnvr-ha/<camera>/…`, kept separate from another RustNVR instance. |

Camera sensors, detections, and buttons appear in Home Assistant via MQTT
auto-discovery.

## Network

- The interface is served through Home Assistant (ingress): no port needs to be
  opened.
- In the app's **Network** tab: port **8080** also exposes the interface
  directly (`http://<home-assistant>:8080`, plain HTTP), and port **8554**
  exposes RTSP camera restreaming if enabled in RustNVR (Settings → Network).
- ONVIF multicast discovery does not pass through the app container: if a
  camera does not appear under "Scan network", enter its address manually.

## Updates

The app version follows RustNVR releases. Updating preserves your
configuration, accounts, and recordings.
