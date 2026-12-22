# Greip - Fraud Prevention: Get IBAN Lookup

Retrieves IBAN lookup data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-iban-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-iban-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iban": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-iban-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iban": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iban` | string | yes | The IBAN value to validate and enrich. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": {},
      "custom_rules_applied": {},
      "formats": {},
      "isValid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | object |  |
| `custom_rules_applied` | object |  |
| `formats` | object |  |
| `isValid` | boolean |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /lookup/iban` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-iban-lookup.md) for the provider-specific parameters and requirements.

