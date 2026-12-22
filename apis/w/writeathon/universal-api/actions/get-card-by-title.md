# Writeathon: Get Card By Title

Retrieves a Writeathon card by title.

```
POST https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/get-card-by-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Writeathon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/get-card-by-title/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/get-card-by-title/run', {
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
| `title` | string | yes | The exact Writeathon card title to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "content": "string",
        "created": "string",
        "id": "string",
        "title": "string",
        "updated": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.content` | string |  |
| `data.created` | string |  |
| `data.id` | string |  |
| `data.title` | string |  |
| `data.updated` | string |  |

## Native endpoint

Through the native Writeathon API, this operation is `POST /v1/users/{{credentials.userId}}/cards/get` (base URL `https://api.writeathon.cn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-card-by-title.md) for the provider-specific parameters and requirements.

