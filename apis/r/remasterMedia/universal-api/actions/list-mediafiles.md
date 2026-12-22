# RemasterMedia: List Mediafiles

Retrieves mediafiles from RemasterMedia.

```
POST https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-mediafiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RemasterMedia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-mediafiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-04-19T00:00:00Z",
    "to": "2026-04-20T23:59:59Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/list-mediafiles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-04-19T00:00:00Z",
      "to": "2026-04-20T23:59:59Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | Beginning of time range as RFC3339. Default: `2026-04-19T00:00:00Z`. |
| `to` | date | yes | End of time range as RFC3339. Default: `2026-04-20T23:59:59Z`. |
| `page` | number | no | Page number. Defaults to 1. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mediafiles": [
        {
          "action": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "expires_at": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "metadata": {},
          "options": {},
          "status": "string",
          "updated_at": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com",
          "user_data": {},
          "webhook_url": "https://example.com"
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
| `mediafiles` | array<object> | Mediafiles in the requested time range. |
| `mediafiles[].action` | string |  |
| `mediafiles[].created_at` | date |  |
| `mediafiles[].expires_at` | date |  |
| `mediafiles[].id` | string |  |
| `mediafiles[].metadata` | object |  |
| `mediafiles[].options` | object |  |
| `mediafiles[].status` | string |  |
| `mediafiles[].updated_at` | date |  |
| `mediafiles[].url` | string |  |
| `mediafiles[].user_data` | object |  |
| `mediafiles[].webhook_url` | string |  |

## Native endpoint

Through the native RemasterMedia API, this operation is `GET /mediafiles` (base URL `https://api-sandbox.remastermedia.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mediafiles.md) for the provider-specific parameters and requirements.

