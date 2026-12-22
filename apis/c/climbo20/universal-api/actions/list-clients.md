# Climbo 2.0: List Clients

Retrieves agency clients from Climbo 2.0.

```
POST https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Climbo 2.0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/list-clients/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | If not set returns the first page. Default: `1`. |
| `planId` | string | no | Filter by plan ID. |
| `status` | string | no | Filter by customer status. |
| `email` | string | no | Filter by customer email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessName": "Ava Chen",
      "createdAt": "string",
      "email": "ava@example.com",
      "id": "string",
      "locationCount": 1,
      "planId": "string",
      "source": "string",
      "status": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessName` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `id` | string |  |
| `locationCount` | number |  |
| `planId` | string |  |
| `source` | string |  |
| `status` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native Climbo 2.0 API, this operation is `GET /clients` (base URL `https://api.climbo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

