# Grist: List Columns

Finds columns in a Grist table.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-columns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | yes | Document ID |
| `tableId` | list<string> | yes | Table ID (e.g. Table1) |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hidden` | boolean | no | Include hidden columns |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columns": [
        {
          "fields": {
            "colRef": 1,
            "description": "string",
            "displayCol": 1,
            "formula": "string",
            "isFormula": true,
            "label": "string",
            "parentId": 1,
            "parentPos": 1,
            "recalcDeps": {},
            "recalcWhen": 1,
            "reverseCol": 1,
            "rules": {},
            "summarySourceCol": 1,
            "type": "string",
            "untieColIdFromLabel": true,
            "visibleCol": 1,
            "widgetOptions": "string"
          },
          "id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columns[].fields.colRef` | number |  |
| `columns[].fields.description` | string |  |
| `columns[].fields.displayCol` | number |  |
| `columns[].fields.formula` | string |  |
| `columns[].fields.isFormula` | boolean |  |
| `columns[].fields.label` | string |  |
| `columns[].fields.parentId` | number |  |
| `columns[].fields.parentPos` | number |  |
| `columns[].fields.recalcDeps` | object |  |
| `columns[].fields.recalcWhen` | number |  |
| `columns[].fields.reverseCol` | number |  |
| `columns[].fields.rules` | object |  |
| `columns[].fields.summarySourceCol` | number |  |
| `columns[].fields.type` | string |  |
| `columns[].fields.untieColIdFromLabel` | boolean |  |
| `columns[].fields.visibleCol` | number |  |
| `columns[].fields.widgetOptions` | string |  |
| `columns[].id` | string |  |

## Native endpoint

Through the native Grist API, this operation is `GET /docs/:docId/tables/:tableId/columns` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-columns.md) for the provider-specific parameters and requirements.

