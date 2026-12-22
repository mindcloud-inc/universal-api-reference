# Timeular: Generate Report

Generates a time entry report in your Timeular workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/generate-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "fileType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/generate-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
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
| `activities` | string | no |  |
| `date` | string | yes |  |
| `fileType` | string | yes |  |
| `folders` | string | no |  |
| `mentions` | string | no |  |
| `noteQuery` | string | no |  |
| `operator` | string | no |  |
| `tags` | string | no |  |
| `users` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "timeEntries": [
        {
          "activity": {
            "color": "string",
            "folderId": "string",
            "id": "string",
            "name": "Ava Chen"
          },
          "duration": {
            "startedAt": "string",
            "stoppedAt": "string"
          },
          "folder": {
            "id": "string",
            "name": "Ava Chen"
          },
          "id": "string",
          "note": {
            "mentions": [
              {
                "folderId": "string",
                "id": 1,
                "key": "string",
                "label": "string",
                "scope": "string"
              }
            ],
            "tags": [
              [
                "string"
              ]
            ],
            "text": "string"
          },
          "timezone": "string",
          "user": {
            "email": "ava@example.com",
            "id": "string",
            "name": "Ava Chen"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `timeEntries[].activity.color` | string |  |
| `timeEntries[].activity.folderId` | string |  |
| `timeEntries[].activity.id` | string |  |
| `timeEntries[].activity.name` | string |  |
| `timeEntries[].duration.startedAt` | string |  |
| `timeEntries[].duration.stoppedAt` | string |  |
| `timeEntries[].folder.id` | string |  |
| `timeEntries[].folder.name` | string |  |
| `timeEntries[].id` | string |  |
| `timeEntries[].note.mentions[].folderId` | string |  |
| `timeEntries[].note.mentions[].id` | number |  |
| `timeEntries[].note.mentions[].key` | string |  |
| `timeEntries[].note.mentions[].label` | string |  |
| `timeEntries[].note.mentions[].scope` | string |  |
| `timeEntries[].note.tags[]` | array<string> |  |
| `timeEntries[].note.text` | string |  |
| `timeEntries[].timezone` | string |  |
| `timeEntries[].user.email` | string |  |
| `timeEntries[].user.id` | string |  |
| `timeEntries[].user.name` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `POST /api/v4/report` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-report.md) for the provider-specific parameters and requirements.

