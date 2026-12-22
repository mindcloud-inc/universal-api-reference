# Hyperise: List Short Links

Retrieves short links from Hyperise.

```
POST https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-short-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-short-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-short-links/run', {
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
          "createdAt": "string",
          "desc": "string",
          "id": 1,
          "link": "https://example.com",
          "linkHash": "https://example.com",
          "title": "string",
          "updatedAt": "string",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].createdAt` | string |  |
| `data[].desc` | string |  |
| `data[].id` | number |  |
| `data[].link` | string |  |
| `data[].linkHash` | string |  |
| `data[].title` | string |  |
| `data[].updatedAt` | string |  |
| `data[].url` | string |  |

## Native endpoint

Through the native Hyperise API, this operation is `GET /short-links` (base URL `https://app.hyperise.io/api/v1/regular`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-short-links.md) for the provider-specific parameters and requirements.

