# <img src="https://images.mindcloud.co/apps/icons/app-wright_1771351967479.png" alt="AppWright logo" width="28" height="28"> AppWright: Universal API

AppWright through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/appWright/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.appwright.com/
- **Vendor API docs:** https://docs.google.com/document/d/15cwpi-qdWiPcsSMziG8V41RzlJLw4yNqg0N0h_Em7xA/edit?tab=t.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search SQL](actions/search-sql.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "SQL": "string"
  }
}'
```

## Actions (3)

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search SQL](actions/search-sql.md) | read | Retrieves AppWright data with a SQL select query. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in AppWright. |
| [Update Task Date](actions/update-task-date.md) | update | Updates a job task due date in AppWright. |

