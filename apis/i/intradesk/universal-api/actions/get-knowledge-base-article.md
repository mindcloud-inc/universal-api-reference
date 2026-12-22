# Intradesk: Get Knowledge Base Article

Retrieves a knowledge base article from Intradesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-knowledge-base-article/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intradesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-knowledge-base-article/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/get-knowledge-base-article/run', {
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
| `id` | string | yes | Knowledge base article identifier from Intradesk Knowledgebase API path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdat": "2026-05-07T12:00:00.000Z",
      "createdby": "string",
      "createdid": 1,
      "description": "string",
      "files": "string",
      "id": 1,
      "name": "Ava Chen",
      "servicepath": [
        {}
      ],
      "services": [
        {}
      ],
      "updatedat": "2026-05-07T12:00:00.000Z",
      "updatedby": "string",
      "updatedid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdat` | date |  |
| `createdby` | string |  |
| `createdid` | number |  |
| `description` | string |  |
| `files` | string |  |
| `id` | number |  |
| `name` | string |  |
| `servicepath` | array<object> |  |
| `services` | array<object> |  |
| `updatedat` | date |  |
| `updatedby` | string |  |
| `updatedid` | number |  |

## Native endpoint

Through the native Intradesk API, this operation is `GET /knowledgebase/api/v1/Kb/{id}` (base URL `https://apigw.intradesk.ru`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-knowledge-base-article.md) for the provider-specific parameters and requirements.

