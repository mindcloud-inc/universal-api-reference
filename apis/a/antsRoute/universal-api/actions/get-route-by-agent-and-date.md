# AntsRoute: Get Route by Agent and Date

Retrieves an AntsRoute route by agent and date.

```
POST https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-route-by-agent-and-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AntsRoute `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-route-by-agent-and-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentEmail": "ava@example.com",
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-route-by-agent-and-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentEmail": "ava@example.com",
      "date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentEmail` | string | yes |  |
| `date` | string | yes | format: yyyy-MM-dd |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AntsRoute API returns.

## Native endpoint

Through the native AntsRoute API, this operation is `GET /capi/route/:agentEmail/:date` (base URL `https://app.antsroute.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-route-by-agent-and-date.md) for the provider-specific parameters and requirements.

