# UiPath Orchestrator: Stop job



```
POST https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/stop-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UiPath Orchestrator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/stop-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": 1,
    "strategy": "Stop"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/stop-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": 1,
      "strategy": "Stop"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | number | yes | The numeric job ID to stop. |
| `strategy` | string | yes | The stop strategy, such as Kill or Stop. Default: `Stop`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "State": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `State` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native UiPath Orchestrator API, this operation is `POST /odata/Jobs/UiPath.Server.Configuration.OData.StopJob` (base URL `https://cloud.uipath.com/{{credentials.organizationName}}/{{credentials.tenantName}}/orchestrator_`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stop-job.md) for the provider-specific parameters and requirements.

