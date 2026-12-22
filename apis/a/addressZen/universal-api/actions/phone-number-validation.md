# AddressZen: Phone Number Validation

Retrieves phone number validation details from AddressZen.

```
POST https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/phone-number-validation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddressZen `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/phone-number-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "+14155552671"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addressZen/actions/phone-number-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "+14155552671"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Phone number to validate Example: `+14155552671`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "currentCarrier": {
        "country": "string",
        "name": "Ava Chen",
        "networkCode": "string",
        "networkType": "string"
      },
      "internationalFormat": "string",
      "isoCountry": "string",
      "isoCountry2": "string",
      "nationalFormat": "string",
      "originalCarrier": {
        "country": "string",
        "name": "Ava Chen",
        "networkCode": "string",
        "networkType": "string"
      },
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `currentCarrier.country` | string |  |
| `currentCarrier.name` | string |  |
| `currentCarrier.networkCode` | string |  |
| `currentCarrier.networkType` | string |  |
| `internationalFormat` | string |  |
| `isoCountry` | string |  |
| `isoCountry2` | string |  |
| `nationalFormat` | string |  |
| `originalCarrier.country` | string |  |
| `originalCarrier.name` | string |  |
| `originalCarrier.networkCode` | string |  |
| `originalCarrier.networkType` | string |  |
| `valid` | boolean |  |

## Native endpoint

Through the native AddressZen API, this operation is `GET /phone_numbers` (base URL `https://api.addresszen.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/phone-number-validation.md) for the provider-specific parameters and requirements.

