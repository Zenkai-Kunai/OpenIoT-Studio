# OpenIoT Studio v1.3 — MQTT Connection Center backend contract

The GitHub Pages site is a static frontend. It cannot create MQTT brokers, keep provider admin credentials secret, authenticate users, or enforce a paid plan. Deploy a backend at the same origin (or configure a trusted API base URL and CORS) before enabling managed connections.

## Required endpoints

All endpoints must require an authenticated user session (secure, HttpOnly, SameSite cookies or an equivalent short-lived token). Never trust a `userId`, `plan`, `quota`, or broker credential supplied by the browser.

### `GET /api/account/plan`

Example response:

```json
{
  "planName": "Free",
  "connectionAllowance": "1 active connection",
  "summary": "Free tier: limited devices and message throughput. Upgrade for more."
}
```

### `POST /api/brokers/shared`

Creates or retrieves the user's isolated logical connection on OpenIoT's shared broker infrastructure. It must create per-user credentials and enforce topic ACLs.

Request:

```json
{ "connectionType": "shared", "projectId": null }
```

Response:

```json
{
  "broker": {
    "id": "opaque-connection-id",
    "url": "wss://mqtt.example.com:8884/mqtt",
    "username": "scoped-user",
    "password": "short-lived-or-rotatable-secret"
  }
}
```

### `POST /api/brokers/provision`

Provisions an individually managed broker/instance or isolated dedicated namespace, depending on the chosen provider. This endpoint should be idempotent per user and enforce plan quotas.

Request:

```json
{ "connectionType": "dedicated", "projectId": null }
```

Response shape is the same as `/api/brokers/shared`.

## Security and operational requirements

- Provider admin/API keys live only in backend environment secrets, never in HTML, JavaScript, GitHub, or browser storage.
- Authenticate every request. Derive the user identity from the verified session, not request JSON.
- Apply per-user topic ACLs, rate limits, connection limits, message-size limits and quotas.
- Use TLS/WSS, rotate/revoke credentials, and provide a delete/revoke endpoint before production.
- Do not expose broker passwords in logs or analytics. Return only the minimum client credentials needed by that user.
- Validate project ownership and connection ownership server-side.
- Enforce paid plan entitlements server-side; hiding UI controls is not billing enforcement.
- Add payment-provider webhooks and a billing portal before accepting paid subscriptions.
- Add abuse prevention, retention policy, monitoring, backups and incident response.

## Suggested freemium policy (proposal, not active billing)

- Free: one shared connection, small device/message quotas, basic widgets.
- Pro: higher shared quotas, more projects/devices, history retention and automation.
- Dedicated: separately priced individual broker/instance with higher isolation and capacity.

The values and prices must be selected after hosting/provider costs are known. No payment or real quota is active in this frontend build.
