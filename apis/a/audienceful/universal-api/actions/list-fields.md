# Audienceful: List Fields

Retrieves a list of custom fields from Audienceful.

```
POST https://connect.mindcloud.co/v2/universal/apps/audienceful/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Audienceful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audienceful/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/audienceful/actions/list-fields/run', {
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
      "dataName": "Ava Chen",
      "editable": true,
      "id": "string",
      "internal": true,
      "name": "Ava Chen",
      "required": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataName` | string |  |
| `editable` | boolean |  |
| `id` | string |  |
| `internal` | boolean |  |
| `name` | string |  |
| `required` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Audienceful API, this operation is `GET /people/fields/` (base URL `https://app.audienceful.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

