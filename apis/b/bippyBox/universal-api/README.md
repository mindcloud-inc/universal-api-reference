# <img src="https://images.mindcloud.co/apps/icons/bippy-box_1775059451458.png" alt="BippyBox logo" width="28" height="28"> BippyBox: Universal API

BippyBox lets users retrieve account-linked BippyBox data and trigger connected notification boxes from automations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bippyBox/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bippybox.io
- **Vendor API docs:** https://bippybox.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Data](actions/get-user-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Data](actions/get-user-data.md) | read | Retrieves BippyBox account data, devices, colors, and audio files. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger BippyBox](actions/trigger-bippybox.md) | create | Triggers a BippyBox device with audio and color. |

