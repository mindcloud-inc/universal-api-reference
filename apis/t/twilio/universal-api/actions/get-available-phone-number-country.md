# Twilio: Get Available Phone Number Country

Retrieves available phone number details for a country in Twilio.

```
POST https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-available-phone-number-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twilio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-available-phone-number-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryCode": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twilio/actions/get-available-phone-number-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryCode": "US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | yes | Default: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "beta": true,
      "country": "string",
      "countryCode": "string",
      "subresourceUris": {
        "local": "string",
        "mobile": "string",
        "tollFree": "string"
      },
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `beta` | boolean |  |
| `country` | string |  |
| `countryCode` | string |  |
| `subresourceUris.local` | string |  |
| `subresourceUris.mobile` | string |  |
| `subresourceUris.tollFree` | string |  |
| `uri` | string |  |

## Native endpoint

Through the native Twilio API, this operation is `GET /Accounts/:AccountSid/AvailablePhoneNumbers/:CountryCode.json` (base URL `https://api.twilio.com/2010-04-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-available-phone-number-country.md) for the provider-specific parameters and requirements.

