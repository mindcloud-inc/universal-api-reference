# Microsoft SharePoint Online: List List Columns



```
GET https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/list-list-columns
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Microsoft SharePoint Online `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/list-list-columns?connectionId=$CONNECTION_ID&siteId=contoso.sharepoint.com%2CsiteCollectionId%2CsiteId&listId=Documents" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "siteId": "contoso.sharepoint.com,siteCollectionId,siteId",
  "listId": "Documents"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/microsoftSharePointOnline/latest/actions/list-list-columns?${params}`, {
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

