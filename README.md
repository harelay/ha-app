# HARelay Home Assistant App (formerly Add-on)

Secure remote access to your Home Assistant via HARelay.

## Features

- **Easy Setup**: Device pairing via web UI - no manual configuration needed
- **Secure Tunnel**: WebSocket-based encrypted connection
- **WebSocket Proxying**: Full support for Home Assistant's real-time features
- **Auto-reconnect**: Automatic reconnection with status display (backs off up to 10 minutes if HARelay rejects the device; relink to fix)

## Installation

1. Add this repository to Home Assistant:
   - Go to **Settings → Apps → App Store**
   - Click the three dots → **Repositories**
   - Add: `https://github.com/harelay/ha-app`

2. Install **HARelay Tunnel** from the app store

3. Start the app and open the web UI

4. Follow the pairing instructions:
   - Visit the URL shown (harelay.com/link)
   - Log in or create an account
   - Enter the pairing code

5. The app will automatically connect!

## Repository Structure

```
ha-app/
├── repository.yaml           # Repository metadata
└── harelay/                  # HARelay app
    ├── config.yaml
    ├── Dockerfile
    ├── run.py
    └── rootfs/
        ├── run.sh
        └── app/templates/    # Web UI templates
```

## App

| App | Description | Server URL |
|-----|-------------|------------|
| **HARelay Tunnel** | Secure remote access | `https://harelay.com` |

## Configuration

No configuration needed! Just start the app and follow the pairing instructions.

The app asks the Supervisor which port Home Assistant listens on and whether SSL is enabled
(`server_port` / `ssl_certificate` in the `http:` integration), so custom ports and HTTPS work out of the box.

**Optional settings:**
| Option | Description | Default |
|--------|-------------|---------|
| `log_level` | Logging verbosity | `info` |
| `ha_port` | Override the detected Home Assistant port | auto-detected (`8123` fallback) |
| `ha_ssl` | Override whether Home Assistant uses HTTPS | auto-detected (`false` fallback) |

## How It Works

1. **Pairing Mode**: When no credentials are configured, the app displays a pairing code
2. **Device Linking**: User visits harelay.com/link and enters the code
3. **Credential Sync**: The app automatically receives and saves credentials
4. **Tunnel Connection**: WebSocket connection established to HARelay server
5. **Request Proxying**: HTTP requests and WebSocket messages are relayed to Home Assistant

## Web UI

The app provides a web UI accessible from the Home Assistant sidebar (only through Home Assistant: direct requests to port 8099 from the network are refused):

- **Pairing Page**: Shows pairing code and instructions
- **Status Page**: Shows connection status and remote URL
- **Relink Button**: Reset credentials and start pairing again

## Security

- All communication uses TLS encryption
- Connection tokens are never exposed after initial pairing
- The app only makes outbound connections
- Credentials are stored securely in Home Assistant's configuration
- Requests from HARelay only reach Home Assistant itself: plain paths on HA, its WebSocket API and ingress. Anything else (other hosts, the Supervisor, devices on your network) is refused
- The app never adds credentials of its own to requests: Home Assistant's login always applies
- Minimal permissions: only `hassio_api`, to detect Home Assistant's port and SSL setting

## Troubleshooting

### Pairing code expired
Click "Get New Code" or restart the app to generate a fresh pairing code.

### Connection keeps disconnecting
Check your network connection and ensure the HARelay server is accessible.

### Home Assistant not reachable
The app logs the address it uses on startup (`Home Assistant at http://127.0.0.1:8123`). If detection
picks the wrong port or protocol, set `ha_port` / `ha_ssl` in the app configuration and restart the app.

### Relink device
Open the app web UI and click "Relink Device" to start fresh.