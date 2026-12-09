# Microsoft SharePoint Online: Get List Item Fields



```
GET https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/get-list-item-fields
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Microsoft SharePoint Online `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/get-list-item-fields?connectionId=$CONNECTION_ID&siteId=contoso.sharepoint.com%2CsiteCollectionId%2CsiteId&listId=Documents&itemId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
  "listId": "Documents",
  "itemId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/get-list-item-fields?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | SharePoint site ID, for example contoso.sharepoint.com,siteCollectionId,siteId. Example: `contoso.sharepoint.com,siteCollectionId,siteId`. |
| `listId` | string | yes | SharePoint list ID or display name. Example: `Documents`. |
| `itemId` | string | yes | SharePoint list item ID. Example: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft SharePoint Online API returns.

## Native endpoint

Through the native Microsoft SharePoint Online API, this operation is `GET /v1.0/sites/{{siteId}}/lists/{{listId}}/items/{{itemId}}/fields` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-item-fields.md) for the provider-specific parameters and requirements.

