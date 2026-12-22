# CastingWords: Send Refund Issued Webhook Test

Sends a refund issued webhook test from CastingWords.

```
POST https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/send-refund-issued-webhook-test/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CastingWords `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/send-refund-issued-webhook-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/send-refund-issued-webhook-test/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "success": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | number | Provider success flag. |

## Native endpoint

Through the native CastingWords API, this operation is `POST webhook/test/REFUND_ISSUED` (base URL `https://castingwords.com/store/API4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-refund-issued-webhook-test.md) for the provider-specific parameters and requirements.

