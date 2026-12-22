# OptiMonk: Get Campaign Report

Retrieves a campaign report from OptiMonk.

```
POST https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/get-campaign-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OptiMonk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/get-campaign-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/get-campaign-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | The OptiMonk campaign ID. |
| `groupBy` | string | no | Report grouping granularity. |
| `from` | string | no | Start date or datetime. |
| `to` | string | no | End date or datetime. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversionRates": {},
      "conversions": {},
      "impressions": {},
      "period": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversionRates` | object |  |
| `conversions` | object |  |
| `impressions` | object |  |
| `period` | object |  |

## Native endpoint

Through the native OptiMonk API, this operation is `GET /report/{campaignId}` (base URL `https://api.optimonk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-report.md) for the provider-specific parameters and requirements.

