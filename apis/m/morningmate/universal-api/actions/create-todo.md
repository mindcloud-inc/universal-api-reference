# Morningmate: Create Todo

Creates a todo in a Morningmate project.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/create-todo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/create-todo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "registerId": "string",
    "title": "string",
    "todoList[]": [
      {}
    ],
    "todoList[].contents": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/create-todo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "registerId": "string",
      "title": "string",
      "todoList[]": [{}],
      "todoList[].contents": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes |  |
| `registerId` | string | yes |  |
| `title` | string | yes |  |
| `todoList[]` | array<object> | yes |  |
| `todoList[].contents` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "postId": "string",
      "projectId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `postId` | string | Created todo post identifier. |
| `projectId` | string | Morningmate project identifier. |

## Native endpoint

Through the native Morningmate API, this operation is `POST /v1/posts/projects/[:projectId]/todos` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-todo.md) for the provider-specific parameters and requirements.

