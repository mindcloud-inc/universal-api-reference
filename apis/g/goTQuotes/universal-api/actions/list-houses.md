# GoT Quotes: List Houses



```
POST https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/list-houses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoT Quotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/list-houses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/list-houses/run', {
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
      "": [
        {
          "members": [
            {
              "name": "Ava Chen",
              "slug": "string"
            }
          ],
          "name": "Ava Chen",
          "slug": "string"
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
| `[]` | array<object> |  |
| `[].members` | array<object> |  |
| `[].members[].name` | string |  |
| `[].members[].slug` | string |  |
| `[].name` | string |  |
| `[].slug` | string |  |

## Native endpoint

Through the native GoT Quotes API, this operation is `GET /v1/houses` (base URL `https://api.gameofthronesquotes.xyz`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-houses.md) for the provider-specific parameters and requirements.

