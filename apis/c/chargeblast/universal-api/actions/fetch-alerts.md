# Chargeblast: Fetch Alerts

Retrieves alerts from Chargeblast.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargeblast `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-alerts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "alerts": [
        {}
      ],
      "page": 1,
      "per": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts` | array<object> | The alerts returned for the requested page. |
| `page` | number | The current page index returned by Chargeblast. |
| `per` | number | The number of alerts returned per page. |
| `total` | number | The total number of alerts available for the current filters. |

## Native endpoint

Through the native Chargeblast API, this operation is `GET /api/v2/alerts` (base URL `https://api.chargeblast.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/fetch-alerts.md) for the provider-specific parameters and requirements.

