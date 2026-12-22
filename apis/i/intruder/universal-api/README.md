# <img src="https://images.mindcloud.co/apps/icons/intruder_1775591419570.png" alt="Intruder logo" width="28" height="28"> Intruder: Universal API

Manage Intruder targets, scans, and vulnerability issues

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intruder/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.intruder.io
- **Vendor API docs:** https://developers.intruder.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Health](actions/check-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/check-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Api

| Action | Operation | Description |
| --- | --- | --- |
| [Add Target API Schema](actions/add-target-api-schema.md) | create |  |
| [Update Target API Schema](actions/update-target-api-schema.md) | update |  |

### Api Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Target API Schema](actions/delete-target-api-schema.md) | delete |  |
| [List Target API Schemas](actions/list-target-api-schemas.md) | read |  |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Check Health](actions/check-health.md) | read |  |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [List Issues](actions/list-issues.md) | read |  |
| [Snooze Issue](actions/snooze-issue.md) | update |  |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [List Licenses](actions/list-licenses.md) | read |  |

### Occurrence

| Action | Operation | Description |
| --- | --- | --- |
| [List Issue Occurrences](actions/list-issue-occurrences.md) | read |  |
| [List Occurrence Scanner Output](actions/list-occurrence-scanner-output.md) | read |  |
| [Snooze Issue Occurrence](actions/snooze-issue-occurrence.md) | update |  |

### Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scan](actions/cancel-scan.md) | update |  |
| [Create Scan Schedule](actions/create-scan-schedule.md) | create |  |
| [Delete Scan Schedule](actions/delete-scan-schedule.md) | delete |  |
| [List Scans](actions/list-scans.md) | read |  |
| [Retrieve Scan Details](actions/retrieve-scan-details.md) | read |  |
| [Start Scan](actions/start-scan.md) | create |  |
| [Update Scan Schedule](actions/update-scan-schedule.md) | update |  |

### Scan Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Scan Schedules](actions/list-scan-schedules.md) | read |  |

### Target

| Action | Operation | Description |
| --- | --- | --- |
| [Add Target](actions/add-target.md) | create |  |
| [Bulk Add Targets](actions/bulk-add-targets.md) | create |  |
| [Delete Target](actions/delete-target.md) | delete |  |
| [List Targets](actions/list-targets.md) | read |  |

### Target Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Add Target Authentication](actions/add-target-authentication.md) | create |  |
| [Delete Target Authentication](actions/delete-target-authentication.md) | delete |  |
| [List Target Authentications](actions/list-target-authentications.md) | read |  |
| [Update Target Authentication](actions/update-target-authentication.md) | update |  |

### Target Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Target Tag](actions/delete-target-tag.md) | delete |  |

