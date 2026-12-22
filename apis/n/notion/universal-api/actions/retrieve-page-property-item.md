# Notion: Retrieve Page Property Item

Retrieves a page property item from Notion.

```
POST https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-page-property-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-page-property-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page_id": "string",
    "property_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-page-property-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page_id": "string",
      "property_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page_id` | string | yes |  |
| `property_id` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startCursor` | string | no |  |
| `pageSize` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "id": "string",
      "nextCursor": "string",
      "nextUrl": "https://example.com",
      "object": "string",
      "propertyItem": {},
      "results": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean |  |
| `id` | string |  |
| `nextCursor` | string |  |
| `nextUrl` | string |  |
| `object` | string |  |
| `propertyItem` | object |  |
| `results` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Notion API, this operation is `GET /pages/:page_id/properties/:property_id` (base URL `https://api.notion.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-page-property-item.md) for the provider-specific parameters and requirements.

