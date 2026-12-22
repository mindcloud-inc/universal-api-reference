# EARLY: Generate Report

Generates a report in EARLY.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date.start": "string",
    "date.end": "string",
    "fileType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date.start": "string",
      "date.end": "string",
      "fileType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date.start` | string | yes | Report start date in YYYY-MM-DD format. |
| `date.end` | string | yes | Report end date in YYYY-MM-DD format. |
| `fileType` | string | yes | Report file type, for example json. |
| `operator` | string | no | Filter operator, for example OR. |
| `noteQuery` | string | no | Optional note text filter. |
| `activities.ids` | list<string> | no | Optional activity ID list. |
| `activities.status` | string | no | Optional activity status filter. |
| `users.ids` | list<string> | no | Optional user ID list. |
| `folders.ids` | list<string> | no | Optional folder ID list. |
| `tags.ids` | list<number> | no | Optional tag ID list. |
| `mentions.ids` | list<number> | no | Optional mention ID list. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `POST /api/v4/report` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-report.md) for the provider-specific parameters and requirements.

