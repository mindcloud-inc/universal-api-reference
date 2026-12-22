# Doctly: Delete Document



```
POST https://connect.mindcloud.co/v2/universal/apps/doctly/actions/delete-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doctly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doctly/actions/delete-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "98287766-3c8f-4407-9df7-f8c702d046df"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doctly/actions/delete-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "98287766-3c8f-4407-9df7-f8c702d046df"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique document UUID to delete. Example: `98287766-3c8f-4407-9df7-f8c702d046df`. |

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

Through the native Doctly API, this operation is `DELETE /documents/:id` (base URL `https://api.doctly.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-document.md) for the provider-specific parameters and requirements.

