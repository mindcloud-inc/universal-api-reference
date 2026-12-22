# <img src="https://images.mindcloud.co/apps/icons/uplink_1776436170675.png" alt="myUplink logo" width="28" height="28"> myUplink: Universal API

Control and monitor myUplink-connected heating and indoor climate systems through the myUplink public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myUplink/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://myuplink.com
- **Vendor API docs:** https://dev.myuplink.com/documentation/intro?activeTab=intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authorized API Availability](actions/test-authorized-api-availability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myUplink/actions/test-authorized-api-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Availability](actions/test-api-availability.md) | read | Tests public API availability in myUplink. |
| [Test Authorized API Availability](actions/test-authorized-api-availability.md) | read | Tests authorized API availability in myUplink. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Systems](actions/get-my-systems.md) | read | Retrieves systems for the authenticated myUplink user. |

