# Veriphone: Validate Phone Number



```
POST https://connect.mindcloud.co/v2/universal/apps/veriphone/actions/validate-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veriphone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veriphone/actions/validate-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veriphone/actions/validate-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | yes | Phone number to validate |
| `defaultCountry` | string | no | Default country code Example: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "country": "string",
      "country_code": "string",
      "country_prefix": 1,
      "e164": "string",
      "international_number": "string",
      "local_number": "string",
      "phone": "string",
      "phone_region": "string",
      "phone_type": "string",
      "phone_valid": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `country` | string |  |
| `country_code` | string |  |
| `country_prefix` | number |  |
| `e164` | string |  |
| `international_number` | string |  |
| `local_number` | string |  |
| `phone` | string |  |
| `phone_region` | string |  |
| `phone_type` | string |  |
| `phone_valid` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native Veriphone API, this operation is `GET /v2/verify` (base URL `https://api.veriphone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-phone-number.md) for the provider-specific parameters and requirements.

