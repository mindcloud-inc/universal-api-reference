# Rev AI: Get Translated Transcript

Retrieves a translated transcript from Rev AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-translated-transcript/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rev AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-translated-transcript/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-translated-transcript/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "language": "string"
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
| `language` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "monologues": [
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
| `monologues` | array<object> |  |

## Native endpoint

Through the native Rev AI API, this operation is `GET /speechtotext/v1/jobs/:id/transcript/translation/:language` (base URL `https://api.rev.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-translated-transcript.md) for the provider-specific parameters and requirements.

