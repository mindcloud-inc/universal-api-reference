# <img src="https://images.mindcloud.co/apps/icons/lemcal-icon-filled-256_1774549115549.png" alt="Lemcal logo" width="28" height="28"> Lemcal: Universal API

Lemcal is a scheduling platform for managing meeting types, booked meetings, and webhooks through the Lemcal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lemcal/latest
- **Category:** Productivity / Scheduling
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lemcal.com
- **Vendor API docs:** https://developer.lemcal.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Authentication](actions/validate-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/validate-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Hooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hook](actions/create-hook.md) | create | Creates a new hook in Lemcal. |
| [Delete Hook](actions/delete-hook.md) | delete | Deletes an existing hook from Lemcal. |

### Meeting Types

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting Type](actions/get-meeting-type.md) | read | Retrieves a meeting type from Lemcal. |
| [List Meeting Types](actions/list-meeting-types.md) | read | Retrieves your meeting types from Lemcal. |
| [Validate Authentication](actions/validate-authentication.md) | read | Retrieves the authenticated user from Lemcal. |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [List Booked Meetings](actions/list-booked-meetings.md) | read | Retrieves your booked meetings from Lemcal. |

