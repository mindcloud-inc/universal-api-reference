# <img src="https://images.mindcloud.co/apps/icons/microsoft-icon_1776176207568.png" alt="Microsoft Intune logo" width="28" height="28"> Microsoft Intune: Universal API

Manage Microsoft Intune device, app, configuration, and policy resources through Microsoft Graph.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftIntune/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/security/business/microsoft-intune
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/intune-graph-overview?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftIntune/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves the signed-in user profile from Microsoft Intune. |

