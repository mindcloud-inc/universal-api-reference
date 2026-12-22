# WakaTime: Get Current Org Dashboard Member Summaries

Retrieves daily summaries for a WakaTime dashboard member.

```
POST https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WakaTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wakaTime/actions/get-current-org-dashboard-member-summaries/run', {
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

Through the native WakaTime API, this operation is `GET /users/current/orgs/:org/dashboards/:dashboard/members/:member/summaries` (base URL `https://api.wakatime.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-org-dashboard-member-summaries.md) for the provider-specific parameters and requirements.

