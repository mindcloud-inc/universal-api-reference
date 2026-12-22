# BASIC: Regenerate API key

Regenerates an API key in BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/regenerate-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/regenerate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/regenerate-api-key/run', {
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
      "key": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "is_private": true,
        "label": "string",
        "roles": "string",
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key.created_at` | date |  |
| `key.id` | string |  |
| `key.is_private` | boolean |  |
| `key.label` | string |  |
| `key.roles` | string |  |
| `key.value` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `POST /project/{id}/key/{key_id}/regenerate` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/regenerate-api-key.md) for the provider-specific parameters and requirements.

