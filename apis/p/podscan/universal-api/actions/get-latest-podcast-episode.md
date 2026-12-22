# Podscan: Get Latest Podcast Episode

Retrieves the latest podcast episode from Podscan.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-latest-podcast-episode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-latest-podcast-episode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "podcast": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-latest-podcast-episode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "podcast": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `podcast` | string | yes | The podcast ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "episode": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `episode` | object |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /podcasts/{podcast}/latest/episode` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-podcast-episode.md) for the provider-specific parameters and requirements.

