# <img src="https://images.mindcloud.co/apps/icons/timizer_1775769703985.png" alt="Timizer logo" width="28" height="28"> Timizer: Universal API

Manage timesheets, clients, missions, and activity reports in Timizer

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timizer/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timizer.io
- **Vendor API docs:** https://api-doc.timizer.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activity Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Activity Report](actions/create-team-activity-report.md) | create | Creates a team activity report in Timizer. |
| [Get Team Activity Report](actions/get-team-activity-report.md) | read | Retrieves a team activity report from Timizer. |
| [List Team Activity Reports](actions/list-team-activity-reports.md) | read | Retrieves team activity reports from Timizer. |
| [Share Team Activity Report](actions/share-team-activity-report.md) | create | Creates a share link for a team activity report in Timizer. |
| [Share Team Activity Report by Email](actions/share-team-activity-report-by-email.md) | create | Shares a team activity report by email in Timizer. |
| [Update Team Activity Report](actions/update-team-activity-report.md) | update | Updates an existing team activity report in Timizer. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Timizer. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Timizer. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Timizer. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Timizer. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Timizer. |

### Client Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Contact](actions/create-client-contact.md) | create | Creates a client contact in Timizer. |
| [Delete Client Contact](actions/delete-client-contact.md) | delete | Deletes an existing client contact from Timizer. |
| [List Client Contacts](actions/list-client-contacts.md) | read | Retrieves contacts for a client from Timizer. |

### Contracted Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contracted Company](actions/create-contracted-company.md) | create | Creates a contracted company in Timizer. |
| [Delete Contracted Company](actions/delete-contracted-company.md) | delete | Deletes an existing contracted company from Timizer. |
| [Get Contracted Company](actions/get-contracted-company.md) | read | Retrieves a contracted company from Timizer. |
| [List Contracted Companies](actions/list-contracted-companies.md) | read | Retrieves contracted companies from Timizer. |
| [Update Contracted Company](actions/update-contracted-company.md) | update | Updates an existing contracted company in Timizer. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Invitations](actions/create-team-invitations.md) | create | Creates team invitations and users if needed in Timizer. |

### Mission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Mission](actions/create-team-mission.md) | create | Creates a team mission in Timizer. |
| [List Team Missions](actions/list-team-missions.md) | read | Retrieves team missions from Timizer. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Timizer. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Timizer. |

