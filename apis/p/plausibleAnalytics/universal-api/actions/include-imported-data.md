# Plausible Analytics: Include Imported Data

Retrieves stats from Plausible Analytics including imported data.

```
POST https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/include-imported-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plausible Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/include-imported-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/include-imported-data/run', {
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
      "dimensions": [
        "string"
      ],
      "importsIncluded": true,
      "metrics": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dimensions` | array<string> |  |
| `importsIncluded` | boolean |  |
| `metrics` | array<number> |  |

## Native endpoint

Through the native Plausible Analytics API, this operation is `POST /api/v2/query` (base URL `https://plausible.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/include-imported-data.md) for the provider-specific parameters and requirements.

