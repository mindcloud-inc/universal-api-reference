# USA.gov: List Spanish Site Visitors by Country

Retrieves Spanish site visitors by country from USA.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visitors-per-country-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USA.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visitors-per-country-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visitors-per-country-json/run', {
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
        [
          {}
        ]
      ],
      "meta": {
        "description": "string",
        "name": "Ava Chen"
      },
      "name": "Ava Chen",
      "totals": {
        "activeUsers": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> | Report rows. |
| `data[].activeUsers` | string | Active users for the country row. |
| `data[].country` | string | Visitor country. |
| `meta.description` | string | Report description. |
| `meta.name` | string | Report display name. |
| `name` | string | Report file name. |
| `totals.activeUsers` | number | Total active users. |

## Native endpoint

Through the native USA.gov API, this operation is `GET /cg-446f64bd-3bff-4571-aaf3-22e7fb880b2d/usagov-analytics/es/top-countries-90-days.json` (base URL `https://s3-us-gov-west-1.amazonaws.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usagov-es-visitors-per-country-json.md) for the provider-specific parameters and requirements.

