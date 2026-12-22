# Digit.ink: Add Batch To Stack



```
POST https://connect.mindcloud.co/v2/universal/apps/digitink/actions/add-batch-to-stack/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digit.ink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/add-batch-to-stack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/add-batch-to-stack/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stackUuid` | string | yes | Stack UUID path parameter. |
| `batchUuid` | string | no | Batch UUID to add to the stack. |
| `issued` | string | no | Issued timestamp to identify the batch to add. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchIds": [
        "string"
      ],
      "issuerUri": "string",
      "stackName": "Ava Chen",
      "stackUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchIds` | array<string> |  |
| `issuerUri` | string |  |
| `stackName` | string |  |
| `stackUuid` | string |  |

## Native endpoint

Through the native Digit.ink API, this operation is `POST /stacks/:stackUuid` (base URL `https://app.digit.ink/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-batch-to-stack.md) for the provider-specific parameters and requirements.

