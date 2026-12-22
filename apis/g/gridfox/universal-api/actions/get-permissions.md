# Gridfox: Get Permissions

Retrieves a user's project permissions from Gridfox.

```
POST https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/get-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gridfox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/get-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/get-permissions/run', {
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
      "accessLevel": "string",
      "canImportExport": true,
      "fields": [
        {}
      ],
      "id": "string",
      "records": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessLevel` | string | Overall access level for the project entity. |
| `canImportExport` | boolean | Whether import/export is permitted. |
| `fields` | array<object> | Field-level permission entries. |
| `id` | string | Permission entity identifier. |
| `records` | array<object> | Record-level permission entries. |

## Native endpoint

Through the native Gridfox API, this operation is `GET /permissions` (base URL `https://api.gridfox.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-permissions.md) for the provider-specific parameters and requirements.

