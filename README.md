# OpenIoT Studio

A static, customizable IoT dashboard starter designed for GitHub Pages.

## Publish on GitHub Pages
1. Create a public GitHub repository (for example `openiot-studio`).
2. Upload **all files and folders** from this project to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published HTTPS URL. On Android Chrome use **⋮ → Add to Home screen / Install app**. On iPhone Safari use **Share → Add to Home Screen**.

The installed web app opens in a standalone window without the normal browser address bar. Browser/OS UI may still appear for permissions, dialogs or external links.

## Save and move projects
- The dashboard automatically saves the current project in browser local storage on that device.
- Click **Export** to download a `.json` project backup.
- On another phone/computer open the site and choose **Import** to load that JSON file.
- Browser storage is local to each browser/device. Clearing site data can erase local projects, so keep exported backups.

## Connections
### MQTT over WebSockets
Enter a broker WebSocket URL such as `wss://broker.example.com:8084/mqtt`, then optional username/password. Configure each widget's topic. Incoming messages update matching widgets; switches/sliders publish values to their configured topic.
Use a broker that supports MQTT over WebSockets, TLS (`wss://`), authentication and topic ACLs. The MQTT.js browser client is loaded from a CDN when connecting.

### HTTP
Set a base API URL and optional bearer token. Widget topics are treated as relative paths. The starter polls GET requests every 5 seconds and sends control values as JSON `{ "value": ... }` with POST.
Your API must support CORS and the expected GET/POST shape; adapt `pollHttp()` and `publish()` for your API.

## Important security and architecture notes
- GitHub Pages only hosts static files. It is not an MQTT broker, database, authentication server or private backend.
- Do not publish shared/private broker credentials or admin tokens in a public dashboard. A password entered in a public browser is not secret from that browser's user.
- For a public multi-user product, add a backend/API with user accounts, per-user project storage, authorization and device credential management. Use per-user broker accounts or a backend gateway.
- This is a starter/MVP, not a universal plug-and-play adapter for every IoT protocol. Device firmware and broker/API topic conventions must match.
- PWA installation requires HTTPS (GitHub Pages provides HTTPS) and a valid manifest/service worker. Some browsers have different install wording/eligibility.

## Current capabilities
Widget add/edit/delete, drag reorder in Edit mode, width selection, value/gauge/switch/slider/chart/text widgets, MQTT WebSocket connection, basic HTTP polling/control, local autosave, JSON export/import, responsive layout, PWA shell and demo dashboard.


## Help & hardware tutorials
The dashboard includes an in-app guide and starter MQTT LED examples for ESP32, ESP8266/NodeMCU, Arduino Uno + W5500, and Raspberry Pi. The shared command topic is `home/led/set`; payload `1` means ON and `0` means OFF. Use a broker with MQTT over WebSockets for the browser and MQTT over TCP for the board. Never publish private credentials in a public repository.


## v1.3 MQTT Connection Center
The header and sidebar now open a Connection Center with three paths: OpenIoT Shared Cloud, individually provisioned Personal MQTT, and a custom bring-your-own broker. It also displays account plan information when the backend is available.

**Important:** Shared and individually provisioned connections are UI/API integrations only until a backend is deployed. The frontend calls:
- `GET /api/account/plan`
- `POST /api/brokers/shared`
- `POST /api/brokers/provision`

See `BACKEND-SETUP.md` for the API contract and security requirements. A missing backend returns a clear error; it does not fabricate a broker connection. Custom MQTT connections continue to work with a broker URL and credentials supplied by the user.

Broker passwords and HTTP bearer tokens are excluded from local project autosaves and JSON exports in this version. Credentials entered for a custom connection remain in page memory until the page is closed or reloaded.
