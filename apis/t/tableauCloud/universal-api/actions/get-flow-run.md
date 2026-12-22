# Tableau Cloud: Get Flow Run

Retrieves a flow run from Tableau Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/get-flow-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tableau Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/get-flow-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/get-flow-run/run', {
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
      "backgroundJobId": "string",
      "completedAt": "string",
      "flowId": "string",
      "id": "string",
      "progress": "string",
      "startedAt": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backgroundJobId` | string | Background job ID. |
| `completedAt` | string | Completion timestamp. |
| `flowId` | string | Flow ID. |
| `id` | string | Flow run ID. |
| `progress` | string | Progress percentage. |
| `startedAt` | string | Start timestamp. |
| `status` | string | Flow run status. |

## Native endpoint

Through the native Tableau Cloud API, this operation is `GET /sites/site-id/flows/runs/flow-run-id` (base URL `https://us-east-1.online.tableau.com/api/3.28`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-flow-run.md) for the provider-specific parameters and requirements.

