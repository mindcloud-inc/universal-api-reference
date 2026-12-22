# Airtable: List Records - Compact

Retrieves selected fields from records in a specific Airtable table.

```
POST https://connect.mindcloud.co/v2/universal/apps/airtable/actions/list-records-compact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airtable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airtable/actions/list-records-compact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseId": "string",
    "fields": "string",
    "tableId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airtable/actions/list-records-compact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseId": "string",
      "fields": "string",
      "tableId": "string"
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
| `baseId` | list<string> | yes |  |
| `filterByFormula` | string | no | Leave blank to return all records in this table. If the record has a blank value for one of the fields specified below, the field is omitted from the response. Wrap column names in curly brackets ({}) and use single quotes ('') to wrap string and date values. Example: {SKU} = '12345' |
| `fields` | list<string> | yes | The Field Names or Field Id to return in the response. (case-sensitive) Accepts multiple values as an array. |
| `tableId` | list<string> | yes |  |
| `offset` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "2026-05-07T12:00:00.000Z",
      "fields": {
        "manufacturer": "string",
        "sku": "string"
      },
      "id": "string",
      "viewRecord": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | date |  |
| `fields.manufacturer` | string |  |
| `fields.sku` | string |  |
| `id` | string |  |
| `viewRecord` | string |  |

## Native endpoint

Through the native Airtable API, this operation is `POST /:baseId/:tableId/listRecords` (base URL `https://api.airtable.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-records-compact.md) for the provider-specific parameters and requirements.

