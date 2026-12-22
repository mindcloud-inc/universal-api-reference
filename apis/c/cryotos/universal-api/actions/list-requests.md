# Cryotos: List Requests



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-requests/run', {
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
      "active": true,
      "creationDate": "string",
      "id": 1,
      "name": "Ava Chen",
      "priority": "string",
      "status": "string",
      "updationDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `creationDate` | string |  |
| `id` | number |  |
| `name` | string |  |
| `priority` | string |  |
| `status` | string |  |
| `updationDate` | string |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/requests` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-requests.md) for the provider-specific parameters and requirements.

