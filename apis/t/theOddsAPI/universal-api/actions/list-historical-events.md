# The Odds: List Historical Events

Retrieves historical events from The Odds API.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Odds `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "sport": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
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
| `date` | string | yes | Historical snapshot timestamp in ISO 8601 format. |
| `sport` | string | yes | The sport key returned by List Sports. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "next_timestamp": "string",
      "previous_timestamp": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `next_timestamp` | string |  |
| `previous_timestamp` | string |  |
| `timestamp` | string |  |

## Native endpoint

Through the native The Odds API, this operation is `GET /v4/historical/sports/:sport/events` (base URL `https://api.the-odds-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-historical-events.md) for the provider-specific parameters and requirements.

