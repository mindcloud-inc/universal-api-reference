# Seven: Get HLR Lookup

Retrieves HLR lookup details from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-hlr-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-hlr-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-hlr-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | The number to be queried. Multiple numbers must be separated by commas. You can enter almost any format; the API formats the number automatically. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country_code": "string",
      "country_name": "Ava Chen",
      "country_prefix": "string",
      "current_carrier": {
        "country": "string",
        "name": "Ava Chen",
        "network_code": "string",
        "network_type": "string"
      },
      "gsm_code": "string",
      "gsm_message": "string",
      "international_format_number": "string",
      "international_formatted": "string",
      "lookup_outcome": true,
      "lookup_outcome_message": "string",
      "national_format_number": "string",
      "original_carrier": {
        "country": "string",
        "name": "Ava Chen",
        "network_code": "string",
        "network_type": "string"
      },
      "ported": "string",
      "reachable": "string",
      "roaming": "string",
      "status": true,
      "status_message": "string",
      "valid_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_code` | string |  |
| `country_name` | string |  |
| `country_prefix` | string |  |
| `current_carrier` | object |  |
| `current_carrier.country` | string |  |
| `current_carrier.name` | string |  |
| `current_carrier.network_code` | string |  |
| `current_carrier.network_type` | string |  |
| `gsm_code` | string |  |
| `gsm_message` | string |  |
| `international_format_number` | string |  |
| `international_formatted` | string |  |
| `lookup_outcome` | boolean |  |
| `lookup_outcome_message` | string |  |
| `national_format_number` | string |  |
| `original_carrier` | object |  |
| `original_carrier.country` | string |  |
| `original_carrier.name` | string |  |
| `original_carrier.network_code` | string |  |
| `original_carrier.network_type` | string |  |
| `ported` | string |  |
| `reachable` | string |  |
| `roaming` | string |  |
| `status` | boolean |  |
| `status_message` | string |  |
| `valid_number` | string |  |

## Native endpoint

Through the native Seven API, this operation is `GET /lookup/hlr` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hlr-lookup.md) for the provider-specific parameters and requirements.

