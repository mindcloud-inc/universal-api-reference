# Tettra: Create Question

Creates a new question in Tettra.

```
POST https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tettra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assignees` | list<number> | no | User IDs to assign the question to. |
| `categoryId` | number | no | Category to ask the question in. |
| `details` | string | no | Additional question details formatted as HTML. |
| `subcategoryId` | number | no | Subcategory to ask the question in. |
| `title` | string | yes | Question title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "questionUrl": "https://example.com",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `questionUrl` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Tettra API, this operation is `POST /teams/85329/questions` (base URL `https://app.tettra.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-question.md) for the provider-specific parameters and requirements.

