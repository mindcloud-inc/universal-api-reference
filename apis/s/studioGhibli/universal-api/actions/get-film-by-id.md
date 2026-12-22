# Studio Ghibli: Get Film by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-film-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Studio Ghibli `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-film-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-film-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Resource UUID documented by the provider. |
| `fields` | string | no | Optional comma-separated list of response fields documented by the provider. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "director": "string",
      "id": "string",
      "image": "string",
      "locations": [
        "string"
      ],
      "movie_banner": "string",
      "original_title": "string",
      "original_title_romanised": "string",
      "people": [
        "string"
      ],
      "producer": "string",
      "release_date": "string",
      "rt_score": "string",
      "running_time": "string",
      "species": [
        "string"
      ],
      "title": "string",
      "url": "https://example.com",
      "vehicles": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Film description. |
| `director` | string | Director name. |
| `id` | string | Provider UUID. |
| `image` | string | Provider image URL. |
| `locations` | array<string> | Related location URLs. |
| `movie_banner` | string | Provider banner URL. |
| `original_title` | string | Native original-language title. |
| `original_title_romanised` | string | Native romanised title. |
| `people` | array<string> | Related person URLs. |
| `producer` | string | Producer name. |
| `release_date` | string | Provider release-year string. |
| `rt_score` | string | Provider Rotten Tomatoes score string. |
| `running_time` | string | Provider running-time string. |
| `species` | array<string> | Related species URLs. |
| `title` | string | Film title. |
| `url` | string | Canonical resource URL. |
| `vehicles` | array<string> | Related vehicle URLs. |

## Native endpoint

Through the native Studio Ghibli API, this operation is `GET /films/:id` (base URL `https://ghibliapi.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-film-by-id.md) for the provider-specific parameters and requirements.

