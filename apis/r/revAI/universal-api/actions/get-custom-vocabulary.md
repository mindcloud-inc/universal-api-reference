# Rev AI: Get Custom Vocabulary

Retrieves a custom vocabulary from Rev AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-custom-vocabulary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rev AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-custom-vocabulary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-custom-vocabulary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackUrl": "https://example.com",
      "completedOn": "string",
      "createdOn": "string",
      "failure": "string",
      "failureDetail": "string",
      "id": "string",
      "metadata": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | string |  |
| `completedOn` | string |  |
| `createdOn` | string |  |
| `failure` | string |  |
| `failureDetail` | string |  |
| `id` | string |  |
| `metadata` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Rev AI API, this operation is `GET /speechtotext/v1/vocabularies/:id` (base URL `https://api.rev.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-vocabulary.md) for the provider-specific parameters and requirements.

