# Tarvent: List Webhooks

Retrieves webhooks from Tarvent.

```
POST https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tarvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-webhooks/run', {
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
      "callBackUrl": "https://example.com",
      "description": "string",
      "enabled": true,
      "id": "string",
      "integrationType": "string",
      "modifiedUtc": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callBackUrl` | string |  |
| `description` | string |  |
| `enabled` | boolean |  |
| `id` | string |  |
| `integrationType` | string |  |
| `modifiedUtc` | date |  |
| `name` | string |  |

## Native endpoint

Through the native Tarvent API, this operation is `POST /graphql` (base URL `https://api.tarvent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

