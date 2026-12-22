# Supernotes: Get All Templates

Retrieves all of your Supernotes templates.

```
POST https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-all-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supernotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-all-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-all-templates/run', {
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
      "createdWhen": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "markup": "string",
      "modifiedWhen": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdWhen` | date |  |
| `id` | string |  |
| `markup` | string |  |
| `modifiedWhen` | date |  |
| `name` | string |  |

## Native endpoint

Through the native Supernotes API, this operation is `GET /templates` (base URL `https://api.supernotes.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-templates.md) for the provider-specific parameters and requirements.

