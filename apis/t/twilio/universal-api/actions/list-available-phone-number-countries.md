# Twilio: List Available Phone Number Countries

Retrieves available phone number countries from Twilio.

```
POST https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-available-phone-number-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twilio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-available-phone-number-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-available-phone-number-countries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "countries": [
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
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries[].beta` | boolean |  |
| `countries[].country` | string |  |
| `countries[].countryCode` | string |  |
| `countries[].subresourceUris.local` | string |  |
| `countries[].subresourceUris.mobile` | string |  |
| `countries[].subresourceUris.tollFree` | string |  |
| `countries[].uri` | string |  |
| `uri` | string |  |

## Native endpoint

Through the native Twilio API, this operation is `GET /Accounts/:AccountSid/AvailablePhoneNumbers.json` (base URL `https://api.twilio.com/2010-04-01`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-available-phone-number-countries.md) for the provider-specific parameters and requirements.

