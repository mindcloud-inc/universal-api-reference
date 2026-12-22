# Subpage: List Trigger Notifications



```
POST https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-trigger-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Subpage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-trigger-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "new_lead"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-trigger-notifications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "new_lead"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | yes | Subpage event type to list notifications for, such as new_lead or new_article. Example: `new_lead`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Subpage API returns.

## Native endpoint

Through the native Subpage API, this operation is `GET /call/api/zapier/listtrigger` (base URL `https://editor.subpage.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-trigger-notifications.md) for the provider-specific parameters and requirements.

