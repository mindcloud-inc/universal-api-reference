# BunnyCDN: Global Search

Searches BunnyCDN resources by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/global-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/global-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/global-search/run', {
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
      "From": 1,
      "Query": "string",
      "SearchResults": [
        {}
      ],
      "Size": 1,
      "Total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `From` | number |  |
| `Query` | string |  |
| `SearchResults` | array<object> |  |
| `Size` | number |  |
| `Total` | number |  |

## Native endpoint

Through the native BunnyCDN API, this operation is `GET /search` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/global-search.md) for the provider-specific parameters and requirements.

