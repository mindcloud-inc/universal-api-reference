# Cloudmersive: Get Country Timezones

Retrieves country time zones from Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-country-timezones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-country-timezones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-country-timezones/run', {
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
| `CountryCodeOrName` | string | no | Country code or country name to evaluate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countryFullName": "Ava Chen",
      "isoTwoLetterCode": "string",
      "successful": true,
      "threeLetterCode": "string",
      "timezones": [
        {
          "baseUtcOffset": "string",
          "name": "Ava Chen",
          "now": "2026-05-07T12:00:00.000Z"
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
| `countryFullName` | string |  |
| `isoTwoLetterCode` | string |  |
| `successful` | boolean |  |
| `threeLetterCode` | string |  |
| `timezones` | array<object> |  |
| `timezones[].baseUtcOffset` | string |  |
| `timezones[].name` | string |  |
| `timezones[].now` | date |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/address/country/get-timezones` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-country-timezones.md) for the provider-specific parameters and requirements.

