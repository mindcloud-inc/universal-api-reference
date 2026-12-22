# Hyperise: List Businesses

Retrieves businesses from Hyperise.

```
POST https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-businesses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-businesses/run', {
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
      "data": [
        {
          "businessName": "Ava Chen",
          "createdAt": "string",
          "email": "ava@example.com",
          "id": 1,
          "updatedAt": "string",
          "website": "string"
        }
      ],
      "meta": {
        "currentPage": 1,
        "lastPage": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].businessName` | string |  |
| `data[].createdAt` | string |  |
| `data[].email` | string |  |
| `data[].id` | number |  |
| `data[].updatedAt` | string |  |
| `data[].website` | string |  |
| `meta.currentPage` | number |  |
| `meta.lastPage` | number |  |
| `meta.total` | number |  |

## Native endpoint

Through the native Hyperise API, this operation is `GET /businesses` (base URL `https://app.hyperise.io/api/v1/regular`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-businesses.md) for the provider-specific parameters and requirements.

