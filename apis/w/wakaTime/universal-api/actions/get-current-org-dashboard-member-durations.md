# WakaTime: Get Current Org Dashboard Member Durations

Retrieves daily durations for a WakaTime dashboard member.

```
POST https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-durations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WakaTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-durations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-durations/run', {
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
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native WakaTime API, this operation is `GET /users/current/orgs/:orgs/dashboards/:dashboard/members/:member/durations` (base URL `https://api.wakatime.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-org-dashboard-member-durations.md) for the provider-specific parameters and requirements.

