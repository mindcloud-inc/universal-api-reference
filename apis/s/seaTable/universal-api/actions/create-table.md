# SeaTable: Create Table

Creates a table in a SeaTable base.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/create-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/create-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/create-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "columns": [
        {}
      ],
      "headerSettings": {},
      "idRowMap": {},
      "isHeaderLocked": true,
      "name": "Ava Chen",
      "rows": [
        {}
      ],
      "summaryConfigs": {},
      "views": [
        {}
      ],
      "viewStructure": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `columns` | array<object> |  |
| `headerSettings` | object |  |
| `idRowMap` | object |  |
| `isHeaderLocked` | boolean |  |
| `name` | string |  |
| `rows` | array<object> |  |
| `summaryConfigs` | object |  |
| `views` | array<object> |  |
| `viewStructure` | object |  |

## Native endpoint

Through the native SeaTable API, this operation is `POST /api-gateway/api/v2/dtables/:base_uuid/tables/` (base URL `https://cloud.seatable.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-table.md) for the provider-specific parameters and requirements.

