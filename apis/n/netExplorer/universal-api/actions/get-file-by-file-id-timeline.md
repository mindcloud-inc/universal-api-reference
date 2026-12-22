# NetExplorer: Get File Timeline



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-file-by-file-id-timeline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-file-by-file-id-timeline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-file-by-file-id-timeline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "users": [
          "string"
        ],
        "usersCount": 1
      },
      "date": "2026-05-07T12:00:00.000Z",
      "env": "string",
      "extended": [
        {
          "data": "string",
          "date": "2026-05-07T12:00:00.000Z",
          "env": "string",
          "geo": "string",
          "id": 1,
          "owner": "string",
          "ownerId": 1,
          "type": 1
        }
      ],
      "geo": "string",
      "id": 1,
      "owner": "string",
      "ownerId": 1,
      "subtype": 1,
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.users` | array<string> |  |
| `data.usersCount` | number |  |
| `date` | date |  |
| `env` | string |  |
| `extended` | array<object> |  |
| `extended[].data` | string |  |
| `extended[].date` | date |  |
| `extended[].env` | string |  |
| `extended[].geo` | string |  |
| `extended[].id` | number |  |
| `extended[].owner` | string |  |
| `extended[].ownerId` | number |  |
| `extended[].type` | number |  |
| `geo` | string |  |
| `id` | number |  |
| `owner` | string |  |
| `ownerId` | number |  |
| `subtype` | number |  |
| `type` | number |  |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /file/:fileId/timeline` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-by-file-id-timeline.md) for the provider-specific parameters and requirements.

