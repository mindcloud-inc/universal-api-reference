# Port API AI: Review Auto Discovery Suggestions

Reviews auto-discovery suggestions in Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/review-auto-discovery-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/review-auto-discovery-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkAction": {},
    "invocationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/review-auto-discovery-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkAction": {},
      "invocationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkAction` | object | yes | Bulk review action object. |
| `invocationId` | string | yes | The auto-discovery invocation identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Port API AI API, this operation is `POST /ai/entities-auto-discovery/:invocation_id/review` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/review-auto-discovery-suggestions.md) for the provider-specific parameters and requirements.

