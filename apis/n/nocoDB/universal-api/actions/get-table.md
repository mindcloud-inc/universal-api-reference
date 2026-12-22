# NocoDB: Get Table

Retrieves table schema details from NocoDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/get-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NocoDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/get-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseId": "string",
    "tableId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/get-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseId": "string",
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
| `baseId` | string | yes | Base identifier. |
| `tableId` | string | yes | Table identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseId": "string",
      "displayFieldId": "string",
      "fields": [
        {}
      ],
      "id": "string",
      "meta": {},
      "sourceId": "string",
      "title": "string",
      "views": [
        {}
      ],
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseId` | string |  |
| `displayFieldId` | string |  |
| `fields` | array<object> |  |
| `id` | string |  |
| `meta` | object |  |
| `sourceId` | string |  |
| `title` | string |  |
| `views` | array<object> |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native NocoDB API, this operation is `GET /api/v3/meta/bases/:baseId/tables/:tableId` (base URL `https://app.nocodb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table.md) for the provider-specific parameters and requirements.

