# Changelog

## 1.2.1

- Translated add-on metadata, documentation, logs, and ingress error pages to
  English.

## 1.2.0

- Moved the app to the
  [RustNVR-HomeAssistant](https://github.com/xprezz/RustNVR-HomeAssistant)
  repository alongside the "RustNVR" app (RustNVR running inside Home
  Assistant). No functional changes.

## 1.1.0

- The panel now appears for non-administrator Home Assistant users as well. The
  app only opens it if RustNVR requires a login (permissions are governed by
  the RustNVR account, such as "viewer"); otherwise an informational page
  explains how to configure access. Added the `users` option to restrict access
  to specific Home Assistant accounts; denied users see their username on the
  refusal page so it can be copied into the list.
- Added the `page` option to choose the page opened by the panel (overview,
  video wall, events, images, or playback).
- **Before updating**: if RustNVR has no accounts configured, the panel stays
  closed until an account is created in RustNVR (or `users` is populated).

## 1.0.0

- Initial release: displays the RustNVR interface in the Home Assistant
  sidebar (ingress) when RustNVR runs on another machine.
