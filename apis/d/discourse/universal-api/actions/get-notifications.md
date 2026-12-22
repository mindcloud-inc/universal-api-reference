# Discourse: Get Notifications

Retrieves notifications for the current Discourse user.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-notifications/run', {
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
      "load_more_notifications": "string",
      "notifications": [
        {}
      ],
      "seen_notification_id": 1,
      "total_rows_notifications": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `load_more_notifications` | string |  |
| `notifications` | array<object> |  |
| `seen_notification_id` | number |  |
| `total_rows_notifications` | number |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /notifications.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notifications.md) for the provider-specific parameters and requirements.

