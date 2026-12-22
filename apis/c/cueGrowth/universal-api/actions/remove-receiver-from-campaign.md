# CueGrowth: Remove Receiver From Campaign



```
POST https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/remove-receiver-from-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CueGrowth `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/remove-receiver-from-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1,
    "linkedinUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/remove-receiver-from-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1,
      "linkedinUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | ID of the CSV campaign. |
| `linkedinUrl` | string | yes | LinkedIn URL of the receiver. |
| `email` | string | no | Email of the receiver. |
| `externalId` | string | no | External CRM ID of the receiver. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CueGrowth API returns.

## Native endpoint

Through the native CueGrowth API, this operation is `POST /actions/remove_receiver_from_campaign` (base URL `https://api.cuegrowth.ai/public/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-receiver-from-campaign.md) for the provider-specific parameters and requirements.

