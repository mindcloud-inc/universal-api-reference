# <img src="https://images.mindcloud.co/apps/icons/65db514e1a37a328eaee4b6c-pagerly-logo-256_1774977754067.png" alt="Pagerly logo" width="28" height="28"> Pagerly: Universal API

Manage on-call teams and fetch current on-call users from Pagerly rotation schedules.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pagerly/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pagerly.io
- **Vendor API docs:** https://docs.pagerly.io/api/rotations-endpoint

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves on-call teams from Pagerly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current On-Call Jira Account](actions/get-current-on-call-jira-account.md) | read | Retrieves the current on-call Jira account from Pagerly. |
| [List Current On-Call Users](actions/list-current-on-call-users.md) | read | Retrieves current on-call users from Pagerly. |

