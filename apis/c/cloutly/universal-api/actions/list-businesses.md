# Cloutly: List Businesses

Retrieves businesses connected to your Cloutly account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/list-businesses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloutly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/list-businesses/run', {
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
      "coverPhotoUrl": "https://example.com",
      "id": "string",
      "logoSrc": "string",
      "name": "Ava Chen",
      "rating": "string",
      "sourceMap": [
        "string"
      ],
      "sources": [
        "string"
      ],
      "totalReviews": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `coverPhotoUrl` | string |  |
| `id` | string |  |
| `logoSrc` | string |  |
| `name` | string |  |
| `rating` | string |  |
| `sourceMap` | array |  |
| `sources` | array |  |
| `totalReviews` | number |  |

## Native endpoint

Through the native Cloutly API, this operation is `GET /businesses` (base URL `https://app.cloutly.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-businesses.md) for the provider-specific parameters and requirements.

