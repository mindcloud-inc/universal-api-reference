# Microsoft SharePoint Online: List List Columns



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-list-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft SharePoint Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-list-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
    "listId": "Documents"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-list-columns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
      "listId": "Documents"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | SharePoint site ID, for example contoso.sharepoint.com,siteCollectionId,siteId. Example: `contoso.sharepoint.com,siteCollectionId,siteId`. |
| `listId` | string | yes | SharePoint list ID or display name. Example: `Documents`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculated": {},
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
| `calculated` | object |  |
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

Through the native Microsoft SharePoint Online API, this operation is `GET /v1.0/sites/{{siteId}}/lists/{{listId}}/columns` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-list-columns.md) for the provider-specific parameters and requirements.

