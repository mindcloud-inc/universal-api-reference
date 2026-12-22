# fal.ai: Delete Request Payloads

Deletes fal.ai request payloads and output files.

```
POST https://connect.mindcloud.co/v2/universal/apps/falai/actions/delete-request-payloads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a fal.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/falai/actions/delete-request-payloads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/falai/actions/delete-request-payloads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | fal.ai request ID whose payloads should be deleted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cdn_delete_results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cdn_delete_results` | array<object> |  |

## Native endpoint

Through the native fal.ai API, this operation is `DELETE /models/requests/:requestId/payloads` (base URL `https://api.fal.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-request-payloads.md) for the provider-specific parameters and requirements.

