# Reverse Contact: Fetch Person Reactions



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/fetch-person-reactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/fetch-person-reactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/fetch-person-reactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Public Social profile URL whose reactions should be fetched. |
| `webhookUrl` | string | no | HTTPS callback URL for live results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "status": "string",
        "webhookId": "string"
      },
      "metadata": {
        "executionTimeMs": 1,
        "requestId": "string"
      },
      "quotas": {
        "creditsConsumed": 1,
        "key": {
          "id": "string",
          "minuteRateLimit": {
            "left": 1,
            "limit": 1,
            "nextReset": "2026-05-07T12:00:00.000Z",
            "used": 1
          }
        },
        "workspace": {
          "allowDailyOvercost": true,
          "credits": {
            "left": 1,
            "total": 1,
            "used": 1
          },
          "hasUnlimitedCredits": true,
          "id": "string",
          "minuteRateLimit": {
            "left": 1,
            "limit": 1,
            "nextReset": "2026-05-07T12:00:00.000Z",
            "used": 1
          }
        }
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.status` | string |  |
| `data.webhookId` | string |  |
| `metadata.executionTimeMs` | number |  |
| `metadata.requestId` | string |  |
| `quotas.creditsConsumed` | number |  |
| `quotas.key.id` | string |  |
| `quotas.key.minuteRateLimit.left` | number |  |
| `quotas.key.minuteRateLimit.limit` | number |  |
| `quotas.key.minuteRateLimit.nextReset` | date |  |
| `quotas.key.minuteRateLimit.used` | number |  |
| `quotas.workspace.allowDailyOvercost` | boolean |  |
| `quotas.workspace.credits.left` | number |  |
| `quotas.workspace.credits.total` | number |  |
| `quotas.workspace.credits.used` | number |  |
| `quotas.workspace.hasUnlimitedCredits` | boolean |  |
| `quotas.workspace.id` | string |  |
| `quotas.workspace.minuteRateLimit.left` | number |  |
| `quotas.workspace.minuteRateLimit.limit` | number |  |
| `quotas.workspace.minuteRateLimit.nextReset` | date |  |
| `quotas.workspace.minuteRateLimit.used` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/fetch/persons/reactions/live` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-person-reactions.md) for the provider-specific parameters and requirements.

