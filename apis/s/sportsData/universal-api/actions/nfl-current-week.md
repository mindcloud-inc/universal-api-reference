# SportsData: NFL Current Week

Retrieves the current NFL week from SportsData.

```
POST https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nfl-current-week/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SportsData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nfl-current-week/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/nfl-current-week/run', {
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
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | number | Current NFL week number returned by SportsData. |

## Native endpoint

Through the native SportsData API, this operation is `GET /v3/nfl/scores/json/CurrentWeek` (base URL `https://api.sportsdata.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nfl-current-week.md) for the provider-specific parameters and requirements.

