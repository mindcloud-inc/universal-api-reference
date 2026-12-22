# Sandbox: Search GSTIN

Retrieves GST registration details from Sandbox by GSTIN.

```
POST https://connect.mindcloud.co/v2/universal/apps/sandbox/actions/search-gstin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sandbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sandbox/actions/search-gstin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gstin": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sandbox/actions/search-gstin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gstin": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gstin` | string | yes | GSTIN to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {},
      "timestamp": 1,
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `timestamp` | number |  |
| `transaction_id` | string |  |

## Native endpoint

Through the native Sandbox API, this operation is `POST /gst/compliance/public/gstin/search` (base URL `https://api.sandbox.co.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-gstin.md) for the provider-specific parameters and requirements.

