# Changelog

## 1.5.8

Security update, please install.

- Requests from HARelay can now only reach Home Assistant itself. Before, a crafted request could reach the Supervisor (with the app's access token) or other devices on your network.
- The app no longer adds its own access token to requests; Home Assistant's login always applies.
- Removed the unused `homeassistant_api` and `auth_api` permissions.
- The app's web page only works through Home Assistant (sidebar). Before, other devices on your network could open it on port 8099 and unlink or relink the app.
- Values from the server are escaped on the app's page and validated before they are saved.
- Proxy headers (`X-Forwarded-For` etc.) are no longer passed to Home Assistant, and access tokens and cookies are no longer written to the log.

## 1.5.7

- When HARelay rejects the device (token regenerated or connection deleted), the app now says so and asks you to relink, instead of showing a cryptic error.
- After such a rejection the app retries with growing pauses (30 seconds up to 10 minutes) instead of every 5 seconds. Network problems still reconnect after 5 seconds.

## 1.5.6

- Home Assistant's port and SSL setting are now detected automatically via the Supervisor. Installations with a custom `server_port` or their own SSL certificate (`ssl_certificate` / `ssl_key`) now work out of the box.
- New optional settings `ha_port` and `ha_ssl` to override the detected values.
- The Home Assistant address in use is logged on every connection.

## 1.5.5

- Fixed build issues.

## 1.5.4

- Increased the maximum WebSocket message size to 32 MB (large dashboards and entity lists).
- Added debug logging for proxied requests.

## 1.5.3

- Fixed connection issues.

## 1.5.2

- Renamed "add-on" to "app" to match Home Assistant's new terminology.

## 1.5.1

- Fixed JavaScript modules failing to load by preserving the original response encoding.

## 1.5.0

- Switched the tunnel to a binary MessagePack protocol for faster, smaller transfers.

## 1.4.x

- Static file caching for faster page loads.
- Removed compression between the app and Home Assistant.
- Connection stability improvements.

## 1.3.x

- Connection pooling for better performance.
- Fixed intermittent login failures ("Login attempt failed").
- Fixed log streaming and intermittent JavaScript errors.
- Fixed connection drops.

## 1.2.x

- Web UI with separate templates and updated styling.
- Rewrote credential storage (credentials are no longer shown in the configuration).
- Increased client timeout, removed watchdog.

## 1.0.0

- Initial release.
