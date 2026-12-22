# <img src="https://images.mindcloud.co/apps/icons/lead2team_1774552326587.png" alt="Lead2Team logo" width="28" height="28"> Lead2Team: Universal API

Read Lead2Team profiles, teams, locations, and widget details

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lead2Team/latest
- **Category:** Support / Contact Center
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lead2team.com/
- **Vendor API docs:** https://wiki.lead2team.com/docs-category/add-the-widget-to-your-website/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Widget ID](actions/get-widget-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lead2Team/actions/get-widget-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Profiles](actions/list-profiles.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget ID](actions/get-widget-id.md) | read |  |

