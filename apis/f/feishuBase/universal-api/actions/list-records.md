# Feishu Base: List Records

Retrieves records from a Feishu Base table.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuBase/actions/list-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Base `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuBase/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appToken": "string",
    "tableId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuBase/actions/list-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appToken": "string",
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
| `appToken` | string | yes | Unique identifier of the Feishu Base app. |
| `tableId` | string | yes | Unique identifier of the table inside the Feishu Base app. |
| `viewId` | string | no | Optional view to scope the returned records. |
| `filter` | string | no | Optional Feishu record filter expression. |
| `sort` | string | no | Optional Feishu sort expression array encoded as JSON text. |
| `fieldNames` | string | no | Optional array of field names encoded as JSON text. |
| `textFieldAsArray` | boolean | no | Return multiline text values as an array-rich structure when true. |
| `userIdType` | string | no | Identity type to use for returned user references. |
| `displayFormulaRef` | boolean | no | Return formula and lookup fields using the referenced field format when true. |
| `automaticFields` | boolean | no | Include automatically computed fields such as created and modified metadata when true. |
| `pageToken` | string | no | Pagination token returned by the previous page. |
| `pageSize` | number | no | Maximum number of records to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {},
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `msg` | string |  |

## Native endpoint

Through the native Feishu Base API, this operation is `GET /apps/:app_token/tables/:table_id/records` (base URL `https://open.feishu.cn/open-apis/bitable/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-records.md) for the provider-specific parameters and requirements.

