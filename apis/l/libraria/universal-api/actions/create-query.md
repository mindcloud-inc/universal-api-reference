# Libraria: Create Query

Make queries to a specific chatbot or library.

```
POST https://connect.mindcloud.co/v2/universal/apps/libraria/actions/create-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Libraria `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraria/actions/create-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "libraryId": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/libraria/actions/create-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "libraryId": "string",
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `libraryId` | string | yes | The ID of the library you are going to ask a question. |
| `query` | string | yes | The question you will make to the library. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | no | Optional. Use this for a continuation of the conversation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversationId": "string",
      "metadata": {},
      "reply": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversationId` | string | Use this in follow-up requests for a continuation of the conversation. |
| `metadata` | object | Additional documents, images, and help articles used to generate the reply. |
| `reply` | string | The response from the library for the query provided in the request body. |

## Native endpoint

Through the native Libraria API, this operation is `POST /v2/library/:library_id/query` (base URL `https://api.libraria.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-query.md) for the provider-specific parameters and requirements.

