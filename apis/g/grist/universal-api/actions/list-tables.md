# Grist: List Tables

Finds tables in a Grist document.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-tables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-tables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "tables": [
        {
          "fields": {
            "onDemand": true,
            "primaryViewId": 1,
            "rawViewSectionRef": 1,
            "recordCardViewSectionRef": 1,
            "summarySourceTable": 1,
            "tableRef": 1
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
| `tables[].fields.onDemand` | boolean |  |
| `tables[].fields.primaryViewId` | number |  |
| `tables[].fields.rawViewSectionRef` | number |  |
| `tables[].fields.recordCardViewSectionRef` | number |  |
| `tables[].fields.summarySourceTable` | number |  |
| `tables[].fields.tableRef` | number |  |
| `tables[].id` | string |  |

## Native endpoint

Through the native Grist API, this operation is `GET /docs/:docId/tables` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tables.md) for the provider-specific parameters and requirements.

