# <img src="https://images.mindcloud.co/apps/icons/favicon-apidocs-focusmate-com-48x48_1777482694667.png" alt="Focusmate logo" width="28" height="28"> Focusmate: Universal API

Access Focusmate profile, partner profile, and session history data through the Focusmate Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/focusmate/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.focusmate.com/
- **Vendor API docs:** https://apidocs.focusmate.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/focusmate/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Partner Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner Profile](actions/get-partner-profile.md) | read | Retrieves a user's public Focusmate profile. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sessions](actions/get-sessions.md) | read | Retrieves your Focusmate sessions within a date range. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your personal Focusmate profile data. |

