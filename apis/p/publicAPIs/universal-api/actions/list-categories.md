# Public APIs: List Categories

Retrieves API categories from Public APIs.

```
POST https://connect.mindcloud.co/v2/universal/apps/publicAPIs/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Public APIs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/publicAPIs/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/publicAPIs/actions/list-categories/run', {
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
      "count": 1,
      "entries": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Total number of categories in the dataset. |
| `entries` | array<object> | Category records with name and slug. |

## Native endpoint

Through the native Public APIs API, this operation is `GET /marcelscruz/public-apis/main/db/categories.json` (base URL `https://raw.githubusercontent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

