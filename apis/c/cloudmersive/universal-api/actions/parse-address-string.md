# Cloudmersive: Parse Address String

Parses an address string in Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-address-string/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-address-string/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-address-string/run', {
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
| `AddressString` | string | no | Unstructured address string to parse. |
| `CapitalizationMode` | string | no | Optional capitalization mode for the parsed address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "building": "string",
      "city": "string",
      "countryFullName": "Ava Chen",
      "isoTwoLetterCode": "string",
      "postalCode": "string",
      "stateOrProvince": "string",
      "street": "string",
      "streetNumber": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `building` | string |  |
| `city` | string |  |
| `countryFullName` | string |  |
| `isoTwoLetterCode` | string |  |
| `postalCode` | string |  |
| `stateOrProvince` | string |  |
| `street` | string |  |
| `streetNumber` | string |  |
| `successful` | boolean |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/address/parse` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-address-string.md) for the provider-specific parameters and requirements.

