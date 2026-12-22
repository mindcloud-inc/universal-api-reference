# The Odds: List Sports

Retrieves supported sports from The Odds API.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Odds `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `all` | boolean | no | Set true to include both in-season and out-of-season sports. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "description": "string",
      "group": "string",
      "has_outrights": true,
      "key": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `description` | string |  |
| `group` | string |  |
| `has_outrights` | boolean |  |
| `key` | string |  |
| `title` | string |  |

## Native endpoint

Through the native The Odds API, this operation is `GET /v4/sports/` (base URL `https://api.the-odds-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sports.md) for the provider-specific parameters and requirements.

