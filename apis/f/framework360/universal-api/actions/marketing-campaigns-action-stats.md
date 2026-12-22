# Framework360: List Campaign Action Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/framework360/actions/marketing-campaigns-action-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Framework360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/framework360/actions/marketing-campaigns-action-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string",
    "type": "string",
    "actionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/framework360/actions/marketing-campaigns-action-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string",
      "type": "string",
      "actionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Marketing campaign ID. |
| `type` | string | yes | Campaign action type. |
| `actionId` | string | yes | Campaign action ID. |
| `page` | number | no | Results page number. |
| `limit` | number | no | Maximum number of results per page. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Framework360 API returns.

## Native endpoint

Through the native Framework360 API, this operation is `GET marketing/campaigns/action/stats` (base URL `https://mindcloudstage0.framework360.site/m/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/marketing-campaigns-action-stats.md) for the provider-specific parameters and requirements.

