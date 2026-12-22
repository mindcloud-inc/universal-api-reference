# Synthflow AI Phone Calling: Get Simulation Session

Retrieves a simulation session from Synthflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/synthflowAIPhoneCalling/actions/get-simulation-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Synthflow AI Phone Calling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synthflowAIPhoneCalling/actions/get-simulation-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/synthflowAIPhoneCalling/actions/get-simulation-session/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Synthflow AI Phone Calling API returns.

## Native endpoint

Through the native Synthflow AI Phone Calling API, this operation is `GET /simulation_sessions/:simulation_session_id` (base URL `https://api.synthflow.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-simulation-session.md) for the provider-specific parameters and requirements.

