# USA.gov: Download Spanish Site Domain Visits

Downloads 30-day Spanish site domain visits from USA.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visits-to-all-domains-over-30-days-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USA.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visits-to-all-domains-over-30-days-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAgov/actions/get-usagov-es-visits-to-all-domains-over-30-days-csv/run', {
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Raw CSV response content. |

## Native endpoint

Through the native USA.gov API, this operation is `GET /cg-446f64bd-3bff-4571-aaf3-22e7fb880b2d/usagov-analytics/es/all-domains-30-days.csv` (base URL `https://s3-us-gov-west-1.amazonaws.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usagov-es-visits-to-all-domains-over-30-days-csv.md) for the provider-specific parameters and requirements.

