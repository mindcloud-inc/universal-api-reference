# Usedesk: List Knowledge Base Structure

Retrieves knowledge base directories and categories from Usedesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-knowledge-base-structure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Usedesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-knowledge-base-structure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-knowledge-base-structure/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Knowledge base ID in the system. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        {}
      ],
      "id": 1,
      "image": "string",
      "order": 1,
      "public": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<object> |  |
| `id` | number |  |
| `image` | string |  |
| `order` | number |  |
| `public` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Usedesk API, this operation is `GET /support/:account_id/list` (base URL `https://secure.usedesk.com/uapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-knowledge-base-structure.md) for the provider-specific parameters and requirements.

