# Superthread: List Pages



```
POST https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Superthread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superthread/actions/list-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `archived` | boolean | no | Include archived pages when enabled. |
| `projectId` | string | no | Space ID used to scope pages. |
| `teamId` | string | yes | Workspace ID for the Superthread workspace. |
| `updatedRecently` | boolean | no | Limit results to recently updated pages when enabled. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archive_page_order": [
        "string"
      ],
      "count": 1,
      "cursor": "string",
      "page_order": [
        {}
      ],
      "pages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archive_page_order` | array<string> |  |
| `count` | number |  |
| `cursor` | string |  |
| `page_order` | array<object> |  |
| `pages` | array<object> |  |

## Native endpoint

Through the native Superthread API, this operation is `GET /:team_id/pages` (base URL `https://api.superthread.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pages.md) for the provider-specific parameters and requirements.

