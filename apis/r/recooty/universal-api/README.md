# <img src="https://images.mindcloud.co/apps/icons/recooty-icon_1775833945850.png" alt="Recooty logo" width="28" height="28"> Recooty: Universal API

Access Recooty public job listings with an API key and candidate endpoints with a personal access token.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recooty/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recooty.com/
- **Vendor API docs:** https://api.recooty.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Jobs](actions/list-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recooty/actions/list-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create |  |
| [Get Application](actions/get-application.md) | read |  |
| [List Applications](actions/list-applications.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |

