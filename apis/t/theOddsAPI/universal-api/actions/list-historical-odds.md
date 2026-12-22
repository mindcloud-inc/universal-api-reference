# The Odds: List Historical Odds

Retrieves historical odds from The Odds API.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-odds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Odds `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-odds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "regions": "string",
    "sport": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-historical-odds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "regions": "string",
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
| `bookmakers` | string | no | Optional comma-separated bookmaker keys. Overrides regions when supplied. |
| `date` | string | yes | Historical snapshot timestamp in ISO 8601 format. |
| `dateFormat` | string | no | Optional timestamp format, unix or iso. |
| `markets` | string | no | Optional comma-separated market keys. |
| `oddsFormat` | string | no | Optional odds format such as american or decimal. |
| `regions` | string | yes | Comma-separated regions to include, for example us or us,uk. |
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

Through the native The Odds API, this operation is `GET /v4/historical/sports/:sport/odds` (base URL `https://api.the-odds-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-historical-odds.md) for the provider-specific parameters and requirements.

