# Yutori: Partially Update Scout

Updates specific fields of an existing scout in Yutori.

```
POST https://connect.mindcloud.co/v2/universal/apps/yutori/actions/partially-update-scout/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yutori `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yutori/actions/partially-update-scout/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scoutId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yutori/actions/partially-update-scout/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scoutId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scoutId` | string | yes | The scout UUID. |
| `query` | string | no | Updated scout prompt. |
| `outputInterval` | number | no | Updated output interval in seconds. |
| `userTimezone` | string | no | Updated timezone. |
| `userLocation` | string | no | Updated coarse location. |
| `isPublic` | boolean | no | Whether the scout is publicly accessible. |
| `skipEmail` | boolean | no | If true, email notifications are skipped. |
| `webhookUrl` | string | no | Webhook URL to receive updates. |
| `webhookFormat` | string | no | Webhook payload format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Yutori API returns.

## Native endpoint

Through the native Yutori API, this operation is `PATCH /v1/scouting/tasks/:scout_id` (base URL `https://api.yutori.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/partially-update-scout.md) for the provider-specific parameters and requirements.

