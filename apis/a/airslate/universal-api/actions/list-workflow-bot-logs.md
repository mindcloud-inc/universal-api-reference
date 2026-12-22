# Airslate: List Workflow Bot Logs

Retrieves workflow bot logs from airSlate.

```
POST https://connect.mindcloud.co/v2/universal/apps/airslate/actions/list-workflow-bot-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airslate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airslate/actions/list-workflow-bot-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airslate/actions/list-workflow-bot-logs/run', {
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
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `meta` | object |  |

## Native endpoint

Through the native Airslate API, this operation is `GET /organizations/{organization_id}/templates/{template_id}/flows/{flow_id}/bot-logs` (base URL `https://api.airslate.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-bot-logs.md) for the provider-specific parameters and requirements.

