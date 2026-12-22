# Conexteo: List Models

Finds message templates in Conexteo.

```
POST https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conexteo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-models/run', {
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
      "content": "string",
      "id": 1,
      "name": "Ava Chen",
      "sender": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Model message content. |
| `id` | number | Model identifier. |
| `name` | string | Model name. |
| `sender` | string | Default sender configured for the model. |

## Native endpoint

Through the native Conexteo API, this operation is `GET /models` (base URL `https://api.conexteo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

