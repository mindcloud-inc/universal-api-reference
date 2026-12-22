# Grafana: List Search Sort Options

Retrieves search sort options from Grafana.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-search-sort-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-search-sort-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-search-sort-options/run', {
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
      "sortOptions": [
        {
          "description": "string",
          "displayName": "Ava Chen",
          "meta": "string",
          "name": "Ava Chen"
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
| `sortOptions[].description` | string |  |
| `sortOptions[].displayName` | string |  |
| `sortOptions[].meta` | string |  |
| `sortOptions[].name` | string |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /search/sorting` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-search-sort-options.md) for the provider-specific parameters and requirements.

