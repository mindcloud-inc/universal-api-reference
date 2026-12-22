# Mendato: Get Operation



```
POST https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-operation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-operation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-operation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | yes | GraphQL variables object for the Mendato operation query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "operation": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "duration": 1,
        "executionEndDate": "2026-05-07T12:00:00.000Z",
        "executionEndTime": "string",
        "executionStartDate": "2026-05-07T12:00:00.000Z",
        "executionStartTime": "string",
        "id": "string",
        "instructions": "string",
        "isExecuted": true,
        "missingExecutors": 1,
        "requiredExecutors": 1,
        "toDos": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `operation.createdAt` | date |  |
| `operation.duration` | number |  |
| `operation.executionEndDate` | date |  |
| `operation.executionEndTime` | string |  |
| `operation.executionStartDate` | date |  |
| `operation.executionStartTime` | string |  |
| `operation.id` | string |  |
| `operation.instructions` | string |  |
| `operation.isExecuted` | boolean |  |
| `operation.missingExecutors` | number |  |
| `operation.requiredExecutors` | number |  |
| `operation.toDos[]` | string |  |

## Native endpoint

Through the native Mendato API, this operation is `POST /graphql` (base URL `https://api.mendato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-operation.md) for the provider-specific parameters and requirements.

