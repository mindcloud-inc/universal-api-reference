# Pushover: Cancel Emergency Receipt



```
POST https://connect.mindcloud.co/v2/universal/apps/pushover/actions/cancel-emergency-receipt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pushover `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushover/actions/cancel-emergency-receipt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "receipt": "p3v6Q9x2Lm4N8c1R5t7Y0z2Aa4Bb6C"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushover/actions/cancel-emergency-receipt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "receipt": "p3v6Q9x2Lm4N8c1R5t7Y0z2Aa4Bb6C"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `receipt` | string | yes | Emergency notification receipt to cancel. Example: `p3v6Q9x2Lm4N8c1R5t7Y0z2Aa4Bb6C`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "request": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `request` | string | Pushover request identifier. |
| `status` | number | API status. Returns 1 when the receipt cancel request succeeds. |

## Native endpoint

Through the native Pushover API, this operation is `POST /receipts/:receipt/cancel.json` (base URL `https://api.pushover.net/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-emergency-receipt.md) for the provider-specific parameters and requirements.

