# TPSCheck: Batch check phone numbers



```
POST https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/batch-check-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TPSCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/batch-check-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phones[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/batch-check-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phones[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phones[]` | array<string> | yes | Array of UK phone numbers to verify. TPSCheck documents a maximum of 100 numbers per request on this endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ctps": true,
      "e164": "string",
      "input": "string",
      "line": {
        "country": "string",
        "location": "string",
        "originalCarrier": "string",
        "prefix": "string",
        "type": "string"
      },
      "reachability": {
        "confidence": "string",
        "status": "string"
      },
      "tps": true,
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ctps` | boolean | Whether the number is registered with CTPS. |
| `e164` | string | E.164 formatted phone number. |
| `input` | string | The phone number as submitted. |
| `line` | object | Line metadata for the phone number. |
| `line.country` | string | Country associated with the number. |
| `line.location` | string | Geographic location associated with the number. |
| `line.originalCarrier` | string | Original carrier reported by TPSCheck. |
| `line.prefix` | string | Number prefix. |
| `line.type` | string | Detected line type. |
| `reachability` | object | Reachability metadata for the phone number. |
| `reachability.confidence` | string | Confidence of the reachability assessment. |
| `reachability.status` | string | Reachability status. |
| `tps` | boolean | Whether the number is registered with TPS. |
| `valid` | boolean | Whether the phone number is valid. |

## Native endpoint

Through the native TPSCheck API, this operation is `POST /batch` (base URL `https://api.tpscheck.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-check-phone-numbers.md) for the provider-specific parameters and requirements.

