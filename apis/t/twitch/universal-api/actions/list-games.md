# Twitch: List Games

Retrieves game category records from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-games/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-games/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-games/run', {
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
| `id` | string | no | The ID of the game to get. Specify this parameter up to 100 times. Accepts multiple values as an array. |
| `name` | string | no | The name of the game to get. Specify this parameter up to 100 times. Accepts multiple values as an array. |
| `igdbId` | string | no | The IGDB ID of the game to get. Specify this parameter up to 100 times. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boxArtUrl": "https://example.com",
      "id": "string",
      "igdbId": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boxArtUrl` | string |  |
| `id` | string |  |
| `igdbId` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /games` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-games.md) for the provider-specific parameters and requirements.

