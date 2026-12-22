# Coda: Get Table

Retrieves table details from a Coda doc.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableIdOrName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | list | yes |  |
| `tableIdOrName` | list | yes |  |
| `useUpdatedTableLayouts` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browserLink": "https://example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "displayColumn": {
        "href": "string",
        "id": "string",
        "type": "string"
      },
      "href": "string",
      "id": "string",
      "layout": "string",
      "name": "Ava Chen",
      "parent": {
        "browserLink": "https://example.com",
        "href": "string",
        "id": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "rowCount": 1,
      "sorts": [
        {
          "column": {
            "href": "string",
            "id": "string",
            "type": "string"
          },
          "direction": "string"
        }
      ],
      "tableType": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "viewId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browserLink` | string |  |
| `createdAt` | date |  |
| `displayColumn.href` | string |  |
| `displayColumn.id` | string |  |
| `displayColumn.type` | string |  |
| `href` | string |  |
| `id` | string |  |
| `layout` | string |  |
| `name` | string |  |
| `parent.browserLink` | string |  |
| `parent.href` | string |  |
| `parent.id` | string |  |
| `parent.name` | string |  |
| `parent.type` | string |  |
| `rowCount` | number |  |
| `sorts[].column.href` | string |  |
| `sorts[].column.id` | string |  |
| `sorts[].column.type` | string |  |
| `sorts[].direction` | string |  |
| `tableType` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `viewId` | string |  |

## Native endpoint

Through the native Coda API, this operation is `GET /docs/:docId/tables/:tableIdOrName` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table.md) for the provider-specific parameters and requirements.

