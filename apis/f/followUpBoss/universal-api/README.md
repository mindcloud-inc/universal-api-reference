# <img src="https://images.mindcloud.co/apps/icons/ea913ec-small-fub-logo-mark-rgb-fub-logo-mark-main-small-1_1748980513130.png" alt="Follow Up Boss - Legacy logo" width="28" height="28"> Follow Up Boss - Legacy: Universal API

Manage real estate leads, tasks, appointments, and communication

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/followUpBoss/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.followupboss.com
- **Vendor API docs:** https://docs.followupboss.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBoss/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (2)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Follow Up Boss - Legacy. |
| [List People](actions/list-people.md) | read | Retrieves people from Follow Up Boss - Legacy. |

