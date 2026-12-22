# Smartcat: Get Glossary Import Task Status

Retrieves glossary import task status from Smartcat.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-glossary-import-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-glossary-import-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-glossary-import-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Smartcat glossary import task ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Smartcat glossary import task status |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/glossary/importTaskState/:taskId` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-glossary-import-task-status.md) for the provider-specific parameters and requirements.

