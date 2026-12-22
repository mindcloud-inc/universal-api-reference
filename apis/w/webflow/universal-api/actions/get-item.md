# Webflow: Get Item

Retrieves a staged collection item from Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "itemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "itemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | The unique identifier of the collection. |
| `itemId` | string | yes | The unique identifier of the item. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cmsLocaleId` | string | no | Locale identifier for the returned item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cmsLocaleId": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "fieldData": {},
      "id": "string",
      "isArchived": true,
      "isDraft": true,
      "lastPublished": "2026-05-07T12:00:00.000Z",
      "lastUpdated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cmsLocaleId` | string | CMS locale ID. |
| `createdOn` | date | Creation timestamp. |
| `fieldData` | object | Collection item field values. |
| `id` | string | Item ID. |
| `isArchived` | boolean | Whether the item is archived. |
| `isDraft` | boolean | Whether the item is a draft. |
| `lastPublished` | date | Last published timestamp. |
| `lastUpdated` | date | Last updated timestamp. |

## Native endpoint

Through the native Webflow API, this operation is `GET /collections/:collection_id/items/:item_id` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

