# The Odds: List Scores

Retrieves scores for sports events from The Odds API.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-scores/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Odds `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-scores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sport": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-scores/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sport": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFormat` | string | no | Optional timestamp format, unix or iso. |
| `daysFrom` | string | no | Optional number of days from now to include in scores. |
| `eventIds` | string | no | Optional comma-separated event ids to filter scores. |
| `sport` | string | yes | The sport key returned by List Sports. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "away_team": "string",
      "commence_time": "string",
      "completed": true,
      "home_team": "string",
      "id": "string",
      "last_update": "string",
      "scores": [
        {}
      ],
      "sport_key": "string",
      "sport_title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `away_team` | string |  |
| `commence_time` | string |  |
| `completed` | boolean |  |
| `home_team` | string |  |
| `id` | string |  |
| `last_update` | string |  |
| `scores` | array<object> |  |
| `sport_key` | string |  |
| `sport_title` | string |  |

## Native endpoint

Through the native The Odds API, this operation is `GET /v4/sports/:sport/scores/` (base URL `https://api.the-odds-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scores.md) for the provider-specific parameters and requirements.

