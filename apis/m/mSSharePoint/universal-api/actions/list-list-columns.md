# MS SharePoint: List List Columns

Retrieves columns from a SharePoint list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mSSharePoint/actions/list-list-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MS SharePoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mSSharePoint/actions/list-list-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "listId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mSSharePoint/actions/list-list-columns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string",
      "listId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | Microsoft Graph SharePoint site ID. |
| `listId` | string | yes | SharePoint list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choice": {},
      "columnGroup": "string",
      "dateTime": {},
      "description": "string",
      "displayName": "Ava Chen",
      "hidden": true,
      "id": "string",
      "indexed": true,
      "lookup": {},
      "name": "Ava Chen",
      "number": {},
      "readOnly": true,
      "required": true,
      "text": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choice` | object |  |
| `columnGroup` | string |  |
| `dateTime` | object |  |
| `description` | string |  |
| `displayName` | string |  |
| `hidden` | boolean |  |
| `id` | string |  |
| `indexed` | boolean |  |
| `lookup` | object |  |
| `name` | string |  |
| `number` | object |  |
| `readOnly` | boolean |  |
| `required` | boolean |  |
| `text` | object |  |

## Native endpoint

Through the native MS SharePoint API, this operation is `GET /v1.0/sites/{{siteId}}/lists/{{listId}}/columns` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-list-columns.md) for the provider-specific parameters and requirements.

