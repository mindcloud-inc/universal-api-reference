# STAPI: Get Episode



```
POST https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-episode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-episode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-episode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Episode unique ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "episode": {
        "episodeNumber": 1,
        "seasonNumber": 1,
        "series": {
          "title": "string"
        },
        "title": "string",
        "uid": "string",
        "usAirDate": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `episode` | object |  |
| `episode.episodeNumber` | number |  |
| `episode.seasonNumber` | number |  |
| `episode.series` | object |  |
| `episode.series.title` | string |  |
| `episode.title` | string |  |
| `episode.uid` | string |  |
| `episode.usAirDate` | string |  |

## Native endpoint

Through the native STAPI API, this operation is `GET /v1/rest/episode` (base URL `https://stapi.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-episode.md) for the provider-specific parameters and requirements.

