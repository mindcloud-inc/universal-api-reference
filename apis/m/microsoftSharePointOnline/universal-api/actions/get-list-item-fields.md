# Microsoft SharePoint Online: Get List Item Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/get-list-item-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft SharePoint Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/get-list-item-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
    "listId": "Documents",
    "itemId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/get-list-item-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
      "listId": "Documents",
      "itemId": "1"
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
| `itemId` | string | yes | SharePoint list item ID. Example: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft SharePoint Online API returns.

## Native endpoint

Through the native Microsoft SharePoint Online API, this operation is `GET /v1.0/sites/{{siteId}}/lists/{{listId}}/items/{{itemId}}/fields` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-item-fields.md) for the provider-specific parameters and requirements.

