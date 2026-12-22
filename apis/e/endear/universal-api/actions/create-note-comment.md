# Endear: Create Note Comment



```
POST https://connect.mindcloud.co/v2/universal/apps/endear/actions/create-note-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Endear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/endear/actions/create-note-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.noteId": "string",
    "variables.comment": "string",
    "variables.creatorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/endear/actions/create-note-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.noteId": "string",
      "variables.comment": "string",
      "variables.creatorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.noteId` | string | yes | Note Id for the Endear GraphQL operation. |
| `variables.comment` | string | yes | Comment for the Endear GraphQL operation. |
| `variables.creatorId` | string | yes | Creator Id for the Endear GraphQL operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |

## Native endpoint

Through the native Endear API, this operation is `POST /graphql` (base URL `https://api.endearhq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-note-comment.md) for the provider-specific parameters and requirements.

