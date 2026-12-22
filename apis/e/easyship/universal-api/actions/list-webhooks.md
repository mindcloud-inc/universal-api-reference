# Easyship: List Webhooks

Retrieves a list of webhooks from Easyship.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easyship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "configuration": {},
      "createdAt": "string",
      "endpoint": "string",
      "eventTypes": [
        "string"
      ],
      "id": "string",
      "secretToken": "string",
      "state": "string",
      "updatedAt": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuration` | object |  |
| `createdAt` | string |  |
| `endpoint` | string |  |
| `eventTypes` | array<string> |  |
| `id` | string |  |
| `secretToken` | string |  |
| `state` | string |  |
| `updatedAt` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Easyship API, this operation is `GET /webhooks` (base URL `https://public-api.easyship.com/2024-09`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

