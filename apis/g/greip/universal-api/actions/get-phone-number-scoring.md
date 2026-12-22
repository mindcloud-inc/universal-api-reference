# Greip - Fraud Prevention: Get Phone Number Scoring

Retrieves phone number risk scoring from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-phone-number-scoring/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-phone-number-scoring/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "string",
    "countryCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-phone-number-scoring/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone": "string",
      "countryCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | yes | The phone number to validate. |
| `countryCode` | string | yes | The ISO 3166-1 alpha-2 country code for the phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "custom_rules_applied": {},
      "isValid": true,
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `custom_rules_applied` | object |  |
| `isValid` | boolean |  |
| `reason` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /scoring/phone` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-phone-number-scoring.md) for the provider-specific parameters and requirements.

