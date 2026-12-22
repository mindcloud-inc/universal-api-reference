# Explorium: Get Credit Consumption Aggregation

Retrieves credit consumption aggregation from Explorium API.

```
POST https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-credit-consumption-aggregation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Explorium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-credit-consumption-aggregation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string",
    "mode": "string",
    "resolution": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-credit-consumption-aggregation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "string",
      "toDate": "string",
      "mode": "string",
      "resolution": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | string | yes | Start date and time for the aggregation period in ISO 8601 format. |
| `timezone` | string | no | Timezone for aggregation boundaries. |
| `toDate` | string | yes | End date and time for the aggregation period in ISO 8601 format. |
| `mode` | string | yes | Aggregation mode. |
| `resolution` | string | yes | Aggregation resolution for timely mode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aggregations": [
        {}
      ],
      "fromDate": "string",
      "mode": "string",
      "resolution": "string",
      "responseContext": {},
      "timezone": "string",
      "toDate": "string",
      "totalCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aggregations` | array<object> | Aggregation buckets. |
| `fromDate` | string | Aggregation start date. |
| `mode` | string | Aggregation mode. |
| `resolution` | string | Aggregation resolution. |
| `responseContext` | object | Explorium response metadata. |
| `timezone` | string | Aggregation timezone. |
| `toDate` | string | Aggregation end date. |
| `totalCredits` | number | Total credits consumed in the range. |

## Native endpoint

Through the native Explorium API, this operation is `POST /v1/credits/aggregation` (base URL `https://api.explorium.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credit-consumption-aggregation.md) for the provider-specific parameters and requirements.

