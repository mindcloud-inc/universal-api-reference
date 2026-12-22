# Mendeley: List Folder Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-folder-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendeley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-folder-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "ffb4e999-557c-40b7-8fc9-9b5d5c24847d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-folder-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "ffb4e999-557c-40b7-8fc9-9b5d5c24847d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Identifier of the folder. Example: `ffb4e999-557c-40b7-8fc9-9b5d5c24847d`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mendeley API returns.

## Native endpoint

Through the native Mendeley API, this operation is `GET /folders/:id/documents` (base URL `https://api.mendeley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-folder-documents.md) for the provider-specific parameters and requirements.

