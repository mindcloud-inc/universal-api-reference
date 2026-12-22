# Kite Suite: Get campaign analytics



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-campaign-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-campaign-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-campaign-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign` | string | yes | Campaign ID. |
| `start` | string | no | Start date (YYYY-MM-DD). Defaults to 4 weeks prior. |
| `end` | string | no | End date (YYYY-MM-DD). Defaults to the current date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anylytics": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anylytics` | object |  |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/campaign/analytics` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-analytics.md) for the provider-specific parameters and requirements.

