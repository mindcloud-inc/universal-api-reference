# Bika.ai: List Database Records

Retrieves database records from Bika.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/bikaai/actions/list-database-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bika.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bikaai/actions/list-database-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "nodeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bikaai/actions/list-database-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "nodeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | string | yes | Bika.ai workspace/space ID. |
| `nodeId` | string | yes | Database node ID. In Bika.ai, the node ID is equivalent to the database ID for database resources. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "pageNum": 1,
        "pageSize": 1,
        "records": [
          {
            "createdAt": 1,
            "fields": {},
            "recordId": "string",
            "updatedAt": 1
          }
        ],
        "total": 1
      },
      "message": "string",
      "success": true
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
| `data.pageNum` | number |  |
| `data.pageSize` | number |  |
| `data.records` | array<object> |  |
| `data.records[].createdAt` | number |  |
| `data.records[].fields` | object |  |
| `data.records[].recordId` | string |  |
| `data.records[].updatedAt` | number |  |
| `data.total` | number |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Bika.ai API, this operation is `GET /spaces/:spaceId/resources/databases/:nodeId/records` (base URL `https://bika.ai/api/openapi/bika/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-database-records.md) for the provider-specific parameters and requirements.

