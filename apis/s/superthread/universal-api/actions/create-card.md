# Superthread: Create Card



```
POST https://connect.mindcloud.co/v2/universal/apps/superthread/actions/create-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superthread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superthread/actions/create-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "title": "string",
    "listId": "string",
    "boardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superthread/actions/create-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "title": "string",
      "listId": "string",
      "boardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Workspace ID for the Superthread workspace. |
| `title` | string | yes |  |
| `listId` | string | yes |  |
| `boardId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "card": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `card` | object |  |

## Native endpoint

Through the native Superthread API, this operation is `POST /:team_id/cards` (base URL `https://api.superthread.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-card.md) for the provider-specific parameters and requirements.

