# GatewayAPI SMS: Get SMS Prices

Retrieves GatewayAPI SMS prices by country and prefix.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-sms-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatewayAPI SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-sms-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileformat": "json"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-sms-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileformat": "json"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileformat` | string | yes | Output format for the SMS price list. Default: `json`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "premium": [
        {
          "country": "string",
          "dkk": 1,
          "eur": 1,
          "prefix": 1
        }
      ],
      "standard": [
        {
          "country": "string",
          "dkk": 1,
          "eur": 1,
          "prefix": 1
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
| `premium[].country` | string |  |
| `premium[].dkk` | number |  |
| `premium[].eur` | number |  |
| `premium[].prefix` | number |  |
| `standard[].country` | string |  |
| `standard[].dkk` | number |  |
| `standard[].eur` | number |  |
| `standard[].prefix` | number |  |

## Native endpoint

Through the native GatewayAPI SMS API, this operation is `GET /api/prices/list/sms/:fileformat` (base URL `https://gatewayapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-prices.md) for the provider-specific parameters and requirements.

