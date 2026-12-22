# <img src="https://images.mindcloud.co/apps/icons/das-keyboard5q_1776264210203.png" alt="Das Keyboard 5Q logo" width="28" height="28"> Das Keyboard 5Q: Universal API

Control Das Keyboard 5Q Q Cloud keyboard signals, including creating, listing, reading, coloring, and deleting signal records for 5Q devices.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dasKeyboard5Q/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.daskeyboard.com/
- **Vendor API docs:** https://www.daskeyboard.io/q-api-doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Signals](actions/list-signals.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dasKeyboard5Q/actions/list-signals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Signal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signal](actions/create-signal.md) | create | Creates a signal in Das Keyboard 5Q. |
| [Delete Signal](actions/delete-signal.md) | delete | Deletes a signal from Das Keyboard 5Q. |
| [Delete Signal By Zone](actions/delete-signal-by-zone.md) | delete | Deletes a signal by zone ID from Das Keyboard 5Q. |
| [Get Signal By Zone](actions/get-signal-by-zone.md) | read | Retrieves a signal by zone ID from Das Keyboard 5Q. |
| [List Device Shadow Signals](actions/list-device-shadow-signals.md) | read | Retrieves shadow signals for a device from Das Keyboard 5Q. |
| [List Shadow Signals](actions/list-shadow-signals.md) | read | Retrieves shadow signals from Das Keyboard 5Q. |
| [List Signals](actions/list-signals.md) | read | Retrieves signals from Das Keyboard 5Q. |

### Signal Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signal Color By Zone](actions/get-signal-color-by-zone.md) | read | Retrieves a signal color by zone ID from Das Keyboard 5Q. |

