# Routee: Delete a scheduled bulk send out - campaign

Deletes a scheduled bulk send out - campaign from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/delete-a-scheduled-bulk-send-out-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/delete-a-scheduled-bulk-send-out-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/delete-a-scheduled-bulk-send-out-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | the campaign’s tracking id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Routee API returns.

## Native endpoint

Through the native Routee API, this operation is `DELETE /sms/:trackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-a-scheduled-bulk-send-out-campaign.md) for the provider-specific parameters and requirements.

