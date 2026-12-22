# Quickbase: Query for Data

Queries records from a Quickbase table.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/query-for-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/query-for-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/query-for-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The Quickbase table identifier to query. |
| `select[]` | array<number> | no | Optional array of Quickbase field IDs to return. Leave empty to use the table's default columns. |
| `where` | string | no | Optional Quickbase query-language filter string, for example {'6'.CT.'Acme'}. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortBy[]` | array<object> | no | Optional array of sort objects, each with fieldId and order. |
| `groupBy[]` | array<object> | no | Optional array of group objects, each with fieldId and grouping. |
| `options` | object | no | Optional object containing runQuery options such as top, skip, and compareWithAppLocalTime. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "fields": [
        {}
      ],
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | The returned Quickbase records. |
| `fields` | array<object> | Metadata for the fields included in the result. |
| `metadata` | object | Result metadata including counts and pagination values. |

## Native endpoint

Through the native Quickbase API, this operation is `POST v1/records/query` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-for-data.md) for the provider-specific parameters and requirements.

