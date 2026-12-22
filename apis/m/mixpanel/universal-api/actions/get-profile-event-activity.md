# Mixpanel: Get Profile Event Activity

Retrieves profile event activity from Mixpanel.

```
POST https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-profile-event-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mixpanel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-profile-event-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "distinctIds": "user-1,user-2",
    "fromDate": "2026-03-01",
    "toDate": "2026-03-12"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-profile-event-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "distinctIds": "user-1,user-2",
      "fromDate": "2026-03-01",
      "toDate": "2026-03-12"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `distinctIds` | string | yes | JSON array string of distinct IDs to inspect. Example: `user-1,user-2`. |
| `fromDate` | string | yes | Inclusive start date in YYYY-MM-DD format. Example: `2026-03-01`. |
| `toDate` | string | yes | Inclusive end date in YYYY-MM-DD format. Example: `2026-03-12`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | no | Required when authenticating with a Mixpanel service account. Example: `12345`. |
| `workspaceId` | number | no | Optional Mixpanel workspace ID. Example: `98765`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "events": [
          {
            "event": "string"
          }
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results.events[].event` | string | Event name in the activity stream. |
| `status` | string | Mixpanel response status. |

## Native endpoint

Through the native Mixpanel API, this operation is `GET /query/stream/query` (base URL `https://mixpanel.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile-event-activity.md) for the provider-specific parameters and requirements.

