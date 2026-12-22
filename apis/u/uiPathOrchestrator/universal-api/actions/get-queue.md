# UiPath Orchestrator: Get queue



```
POST https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/get-queue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UiPath Orchestrator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/get-queue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/get-queue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The numeric queue definition ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "EnforceUniqueReference": true,
      "Id": 1,
      "MaxNumberOfRetries": 1,
      "Name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `EnforceUniqueReference` | boolean |  |
| `Id` | number |  |
| `MaxNumberOfRetries` | number |  |
| `Name` | string |  |

## Native endpoint

Through the native UiPath Orchestrator API, this operation is `GET /odata/QueueDefinitions(:id)` (base URL `https://cloud.uipath.com/{{credentials.organizationName}}/{{credentials.tenantName}}/orchestrator_`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue.md) for the provider-specific parameters and requirements.

