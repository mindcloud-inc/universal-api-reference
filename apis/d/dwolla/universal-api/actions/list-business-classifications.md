# Dwolla: List Business Classifications

Retrieves a list of business classifications from Dwolla.

```
POST https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-business-classifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dwolla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-business-classifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/list-business-classifications/run', {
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
      "_embedded": {},
      "_links": {},
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_embedded` | object | Embedded business classification rows returned by Dwolla. |
| `_links` | object | HAL pagination and navigation links for the business classification collection. |
| `total` | number | Total number of matching business classifications. |

## Native endpoint

Through the native Dwolla API, this operation is `GET /business-classifications` (base URL `https://api-sandbox.dwolla.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-classifications.md) for the provider-specific parameters and requirements.

