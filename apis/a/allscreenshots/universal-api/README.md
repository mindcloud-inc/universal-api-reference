# <img src="https://images.mindcloud.co/apps/icons/test_1782738832338.png" alt="Allscreenshots logo" width="28" height="28"> Allscreenshots: Universal API

Capture website screenshots, run bulk jobs, and manage recurring captures

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/allscreenshots/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://allscreenshots.com
- **Vendor API docs:** https://docs.allscreenshots.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Schedules](actions/list-schedules.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Bulk Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Job](actions/create-bulk-job.md) | create | Creates a bulk screenshot job for multiple URLs in Allscreenshots. |
| [Get Bulk Job Status](actions/get-bulk-job-status.md) | read | Retrieves the status of a bulk screenshot job in Allscreenshots. |

### Composition

| Action | Operation | Description |
| --- | --- | --- |
| [Create Composition](actions/create-composition.md) | create | Creates a single image from multiple screenshots in Allscreenshots. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read | Retrieves recurring screenshot schedules from Allscreenshots. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Screenshot](actions/create-screenshot.md) | create | Creates a new website capture in Allscreenshots. |

### Screenshot Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Async Screenshot Job](actions/create-async-screenshot-job.md) | create | Creates a new async screenshot job in Allscreenshots. |
| [Get Screenshot Job Status](actions/get-screenshot-job-status.md) | read | Retrieves the status of an async screenshot job in Allscreenshots. |

### Screenshot Output

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screenshot Job Output Result](actions/get-screenshot-job-output-result.md) | read | Retrieves a specific output from an async screenshot job in Allscreenshots. |

### Screenshot Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screenshot Job Result](actions/get-screenshot-job-result.md) | read | Retrieves the completed result of an async screenshot job in Allscreenshots. |

