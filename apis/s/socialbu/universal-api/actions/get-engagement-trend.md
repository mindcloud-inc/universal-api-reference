# Socialbu: Get Engagement Trend

Retrieves engagement trends from SocialBu insights.

```
POST https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-engagement-trend/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socialbu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-engagement-trend/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-engagement-trend/run', {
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
      "end": "string",
      "engagement": {},
      "start": "string",
      "trend": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | string |  |
| `engagement` | object |  |
| `start` | string |  |
| `trend` | object |  |

## Native endpoint

Through the native Socialbu API, this operation is `GET /insights/accounts/engagement/trend` (base URL `https://socialbu.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-engagement-trend.md) for the provider-specific parameters and requirements.

