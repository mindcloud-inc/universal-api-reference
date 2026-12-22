# Leantime: Search Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/search-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/search-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/search-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.term` | string | no | Project name text to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": {},
      "clientName": {},
      "details": "string",
      "dollarBudget": 1,
      "end": {},
      "hourBudget": "string",
      "id": "string",
      "isFavorite": 1,
      "menuType": "string",
      "modified": "string",
      "name": "Ava Chen",
      "parent": {},
      "parentId": {},
      "parentName": {},
      "start": {},
      "state": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | object |  |
| `clientName` | object |  |
| `details` | string |  |
| `dollarBudget` | number |  |
| `end` | object |  |
| `hourBudget` | string |  |
| `id` | string |  |
| `isFavorite` | number |  |
| `menuType` | string |  |
| `modified` | string |  |
| `name` | string |  |
| `parent` | object |  |
| `parentId` | object |  |
| `parentName` | object |  |
| `start` | object |  |
| `state` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-projects.md) for the provider-specific parameters and requirements.

