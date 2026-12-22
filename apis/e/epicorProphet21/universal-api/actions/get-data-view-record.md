# Epicor Prophet 21: Get Data View Record



```
POST https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/get-data-view-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epicor Prophet 21 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/get-data-view-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "view": "p21_view_oe_hdr",
    "key": "'\''1001234'\''"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/get-data-view-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "view": "p21_view_oe_hdr",
      "key": "'1001234'"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `view` | list<string> | yes | Example: `p21_view_oe_hdr`. |
| `key` | string | yes | OData key expression, including quotes for string keys. For compound keys, name each part and preserve its documented type. Example: `'1001234'`. |
| `select` | string | no | Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Epicor Prophet 21 API returns.

## Native endpoint

Through the native Epicor Prophet 21 API, this operation is `GET /data/erp/views/v1/:view(:key)` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-view-record.md) for the provider-specific parameters and requirements.

