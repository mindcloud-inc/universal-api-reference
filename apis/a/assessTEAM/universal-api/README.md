# <img src="https://images.mindcloud.co/apps/icons/assess-team_1775502377851.png" alt="AssessTEAM logo" width="28" height="28"> AssessTEAM: Universal API

Manage employee evaluations, goals, OKRs, and performance reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assessTEAM/latest
- **Category:** Human Resources / HRIS
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assessteam.com/
- **Vendor API docs:** https://restapi.assessteam.com/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assessTEAM/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Access Token](actions/generate-access-token.md) | read | Retrieves an access token from AssessTEAM. |

### Evaluations Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Evaluations Report](actions/list-evaluations-report.md) | read | Retrieves the evaluations report from AssessTEAM. |

### Performance Indicators Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Performance Indicators Report](actions/list-performance-indicators-report.md) | read | Retrieves the performance indicators report from AssessTEAM. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Add Person](actions/add-person.md) | create | Creates a new person in AssessTEAM. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from AssessTEAM. |
| [Get Person](actions/get-person.md) | read | Retrieves a person by person code from AssessTEAM. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in AssessTEAM. |

### Persons Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Persons Report](actions/list-persons-report.md) | read | Retrieves the persons report from AssessTEAM. |

### Result Areas Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Result Areas Report](actions/list-result-areas-report.md) | read | Retrieves the result areas report from AssessTEAM. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves the teams report from AssessTEAM. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Add Timesheet](actions/add-timesheet.md) | create | Creates a new timesheet entry in AssessTEAM. |
| [Get Timely Timesheet Data](actions/get-timely-timesheet-data.md) | read | Retrieves timely timesheet data from AssessTEAM. |
| [Get Timesheet Data](actions/get-timesheet-data.md) | read | Retrieves recorded timesheet data from AssessTEAM. |

