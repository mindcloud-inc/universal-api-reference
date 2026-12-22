# Gemini: Batch Generate Content

Enqueues a batch generate content job in Gemini.

```
POST https://connect.mindcloud.co/v2/universal/apps/gemini/actions/batch-generate-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gemini `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gemini/actions/batch-generate-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "gemini-2.5-flash:batchGenerateContent",
    "batch": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gemini/actions/batch-generate-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "gemini-2.5-flash:batchGenerateContent",
      "batch": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | yes | Required. Model endpoint token including suffix, for example gemini-2.5-flash:batchGenerateContent. Example: `gemini-2.5-flash:batchGenerateContent`. |
| `batch` | object | yes | Required generate-content batch payload with `model`, `displayName`, and `inputConfig` (either fileName or inline requests). Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metadata": {},
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata` | object | Operation metadata including batch state and stats. |
| `name` | string | Long-running operation resource name. |

## Native endpoint

Through the native Gemini API, this operation is `POST v1beta/models/:model` (base URL `https://generativelanguage.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-generate-content.md) for the provider-specific parameters and requirements.

