# Mocean API: Get Account Pricing



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-account-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-account-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-account-pricing/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `delimiter` | string | no | Optional CSV delimiter. |
| `mcc` | string | no | Optional mobile country code filter. |
| `mnc` | string | no | Optional mobile network code filter. |
| `serviceType` | string | no | Optional pricing service type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "destinations": [
        {
          "country": "string",
          "currency": "string",
          "mcc": "string",
          "mnc": "string",
          "operator": "string",
          "price": "string"
        }
      ],
      "errMsg": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinations` | array<object> |  |
| `destinations[].country` | string |  |
| `destinations[].currency` | string |  |
| `destinations[].mcc` | string |  |
| `destinations[].mnc` | string |  |
| `destinations[].operator` | string |  |
| `destinations[].price` | string |  |
| `errMsg` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Mocean API API, this operation is `GET /rest/2/account/pricing?mocean-resp-format=json` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-pricing.md) for the provider-specific parameters and requirements.

