# Major League Baseball: List all standings types



```
POST https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/config-standings-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Major League Baseball `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/config-standings-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/majorLeagueBaseball/actions/config-standings-types/run', {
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
      "division": "string",
      "league": "string",
      "sport": "string",
      "teamRecords": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `division` | string |  |
| `league` | string |  |
| `sport` | string |  |
| `teamRecords` | string |  |

## Native endpoint

Through the native Major League Baseball API, this operation is `GET /v1/standingsTypes` (base URL `https://statsapi.mlb.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/config-standings-types.md) for the provider-specific parameters and requirements.

