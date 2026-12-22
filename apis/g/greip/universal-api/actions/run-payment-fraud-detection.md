# Greip - Fraud Prevention: Run Payment Fraud Detection

Runs payment fraud detection in Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/run-payment-fraud-detection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/run-payment-fraud-detection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/run-payment-fraud-detection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | object | yes | Structured payment-fraud input object documented by Greip for the scoring request body. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom_rules_applied": {},
      "rules": [
        {}
      ],
      "rulesChecked": 1,
      "rulesDetected": 1,
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `custom_rules_applied` | object |  |
| `rules` | array<object> |  |
| `rulesChecked` | number |  |
| `rulesDetected` | number |  |
| `score` | number |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `POST /scoring/payment` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-payment-fraud-detection.md) for the provider-specific parameters and requirements.

