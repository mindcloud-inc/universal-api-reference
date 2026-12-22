# Ringg AI: Terminate Calls by Call IDs

Terminates active Ringg AI calls by call IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/terminate-calls-by-call-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/terminate-calls-by-call-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/terminate-calls-by-call-ids/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | no | ID of the agent whose calls should be terminated |
| `callIds[]` | array<string> | no | Array of call IDs to terminate |
| `campaignId` | string | no | ID of the campaign whose calls should be terminated |
| `mobileNumbers[]` | array<string> | no | Array of mobile numbers to terminate calls for (max 100) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `PATCH /campaign/terminate` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/terminate-calls-by-call-ids.md) for the provider-specific parameters and requirements.

