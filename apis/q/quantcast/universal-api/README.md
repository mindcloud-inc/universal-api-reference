# <img src="https://images.mindcloud.co/apps/icons/quantcast-icon-512_1776361818026.png" alt="Quantcast logo" width="28" height="28"> Quantcast: Universal API

Quantcast GraphQL API access for organizations, accounts, campaigns, adsets, creatives, teams, surveys, geo resources, and reporting queries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quantcast/latest
- **Category:** Marketing / Advertising
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quantcast.com
- **Vendor API docs:** https://developers.quantcast.com/docs/graphql-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Ad Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Adsets](actions/list-adsets.md) | read | Retrieves adsets from Quantcast. |

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [List Cities](actions/list-cities.md) | read | Retrieves cities from Quantcast. |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Quantcast. |
| [List Metro Areas](actions/list-metro-areas.md) | read | Retrieves metro areas from Quantcast. |
| [List Postcodes](actions/list-postcodes.md) | read | Retrieves postcodes from Quantcast. |
| [List States](actions/list-states.md) | read | Retrieves states from Quantcast. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Creatives](actions/list-creatives.md) | read | Retrieves creatives from Quantcast. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Key Events](actions/list-key-events.md) | read | Retrieves key events from Quantcast. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Quantcast. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from Quantcast. |

### Mappings

| Action | Operation | Description |
| --- | --- | --- |
| [List Creative Assignments](actions/list-creative-assignments.md) | read | Retrieves creative assignments from Quantcast. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Quantcast. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Quantcast. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Metrics Report](actions/get-account-metrics-report.md) | read | Retrieves an account metrics report from Quantcast. |
| [Get Async Attributed Actions Report Download URL](actions/get-async-attributed-actions-report-download-url.md) | read | Retrieves an async attributed actions report download URL from Quantcast. |
| [Get Async Metrics Report Download URL](actions/get-async-metrics-report-download-url.md) | read | Retrieves an async metrics report download URL from Quantcast. |
| [Get Available Breakdowns And Metrics](actions/get-available-breakdowns-and-metrics.md) | read | Retrieves available breakdowns and metrics from Quantcast. |
| [Request Async Attributed Actions Report](actions/request-async-attributed-actions-report.md) | create | Requests an async attributed actions report from Quantcast. |
| [Request Async Metrics Report](actions/request-async-metrics-report.md) | create | Requests an async metrics report from Quantcast. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Quantcast. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Quantcast. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List ISPs](actions/list-isps.md) | read | Retrieves ISPs from Quantcast. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves organization members from Quantcast. |

### Viewer Assignments

| Action | Operation | Description |
| --- | --- | --- |
| [List User Account Assignments](actions/list-user-account-assignments.md) | read | Retrieves user account assignments from Quantcast. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Quantcast. |

