# Numverify: Validate Phone Number

Retrieves validation details for a phone number from Numverify.

```
POST https://connect.mindcloud.co/v2/universal/apps/numverify/actions/validate-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Numverify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numverify/actions/validate-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "+14158586273"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/numverify/actions/validate-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "+14158586273"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | Phone number to validate. Example: `+14158586273`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | no | ISO 3166-1 alpha-2 country code for national-format numbers. Example: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "countryCode": "string",
      "countryName": "Ava Chen",
      "countryPrefix": "string",
      "internationalFormat": "string",
      "lineType": "string",
      "localFormat": "string",
      "location": "string",
      "number": "string",
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `countryCode` | string |  |
| `countryName` | string |  |
| `countryPrefix` | string |  |
| `internationalFormat` | string |  |
| `lineType` | string |  |
| `localFormat` | string |  |
| `location` | string |  |
| `number` | string |  |
| `valid` | boolean |  |

## Native endpoint

Through the native Numverify API, this operation is `GET /validate` (base URL `https://apilayer.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-phone-number.md) for the provider-specific parameters and requirements.

