# Instant: Batch Transact Steps

Applies transaction steps to Instant records.

```
POST https://connect.mindcloud.co/v2/universal/apps/instant/actions/batch-transact-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/batch-transact-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "steps[]": [
      [
        "string"
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instant/actions/batch-transact-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "steps[]": [["string"]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `steps[]` | array<array> | yes | Transaction step array to send to Instant. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tx-id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tx-id` | number | Transaction ID returned by Instant. |

## Native endpoint

Through the native Instant API, this operation is `POST /admin/transact` (base URL `https://api.instantdb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-transact-steps.md) for the provider-specific parameters and requirements.

