# <img src="https://images.mindcloud.co/apps/icons/aqara_1777387017999.png" alt="Aqara Home for CH logo" width="28" height="28"> Aqara Home for CH: Universal API

Connect Aqara Home for China Mainland through Aqara's signed Open Platform APIs for authorization, device, scene, linkage, IR, firmware, and position management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aqaraHomeForCH/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.aqara.com/
- **Vendor API docs:** https://opendoc.aqara.com/en/docs/developmanual/processOverview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Positions](actions/list-positions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForCH/actions/list-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {}
  }
}'
```

## Actions (8)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates Aqara access and refresh tokens from an authorization code. |
| [Get Authorization Code](actions/get-authorization-code.md) | create | Retrieves an Aqara authorization code for account access. |
| [Refresh Access Token](actions/refresh-access-token.md) | update | Refreshes Aqara access and refresh tokens with a refresh token. |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Position](actions/create-position.md) | create | Creates a new position in Aqara Home for CH. |
| [Delete Position](actions/delete-position.md) | delete | Deletes an existing position from Aqara Home for CH. |
| [Get Position Details](actions/get-position-details.md) | read | Retrieves Aqara Home for CH position details by ID. |
| [List Positions](actions/list-positions.md) | read | Retrieves subordinate positions from Aqara Home for CH. |
| [Update Position](actions/update-position.md) | update | Updates an existing position in Aqara Home for CH. |

