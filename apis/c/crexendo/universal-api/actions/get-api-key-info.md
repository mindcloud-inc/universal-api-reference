# Crexendo: Get API Key Info

Retrieves API key info from Crexendo.

```
POST https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/get-api-key-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crexendo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/get-api-key-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/get-api-key-info/run', {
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
      "can-create-keys": "string",
      "created-datetime": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "key-id": "string",
      "readonly": "string",
      "reseller": "string",
      "user-scope": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `can-create-keys` | string |  |
| `created-datetime` | date |  |
| `description` | string |  |
| `key-id` | string |  |
| `readonly` | string |  |
| `reseller` | string |  |
| `user-scope` | string |  |

## Native endpoint

Through the native Crexendo API, this operation is `GET /apikeys/~` (base URL `https://ns-api.com/ns-api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-key-info.md) for the provider-specific parameters and requirements.

