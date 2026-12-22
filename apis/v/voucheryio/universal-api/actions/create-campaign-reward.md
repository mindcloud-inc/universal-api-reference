# Vouchery.io: Create Campaign Reward



```
POST https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/create-campaign-reward/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vouchery.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/create-campaign-reward/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1,
    "type": "string",
    "title": "string",
    "description": "string",
    "value": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/create-campaign-reward/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1,
      "type": "string",
      "title": "string",
      "description": "string",
      "value": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | Campaign ID from the path. |
| `type` | string | yes | Reward type. |
| `title` | string | yes | Reward title. |
| `description` | string | yes | Reward description. |
| `value` | number | yes | Reward value. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vouchery.io API returns.

## Native endpoint

Through the native Vouchery.io API, this operation is `POST /campaigns/:campaign_id/rewards` (base URL `https://mindcloud.sandbox.vouchery.app/api/v2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-campaign-reward.md) for the provider-specific parameters and requirements.

