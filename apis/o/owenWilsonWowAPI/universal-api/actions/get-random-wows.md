# Owen Wilson Wow API: Get Random Wows



```
POST https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-random-wows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Owen Wilson Wow API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-random-wows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-random-wows/run', {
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
| `results` | number | no | Number of random wow results to retrieve. |
| `year` | number | no | Return a random wow from this year. |
| `movie` | string | no | Return a random wow from this movie. |
| `director` | string | no | Return a random wow from this director. |
| `wowInMovie` | number | no | Return a random wow by its occurrence number in the movie. |
| `sort` | string | no | Sort multiple random results by movie, release_date, year, director, or number_current_wow. |
| `direction` | string | no | Sort direction: asc or desc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "audio": "https://example.com",
          "character": "string",
          "current_wow_in_movie": 1,
          "director": "string",
          "full_line": "string",
          "movie": "string",
          "movie_duration": "string",
          "poster": "https://example.com",
          "release_date": "string",
          "timestamp": "string",
          "total_wows_in_movie": 1,
          "video": {},
          "year": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> | Random wow records. |
| `[].audio` | string | Audio URL. |
| `[].character` | string | Owen Wilson character. |
| `[].current_wow_in_movie` | number | Wow occurrence in the movie. |
| `[].director` | string | Movie director. |
| `[].full_line` | string | Full quoted line. |
| `[].movie` | string | Movie title. |
| `[].movie_duration` | string | Movie duration. |
| `[].poster` | string | Movie poster URL. |
| `[].release_date` | string | Movie release date. |
| `[].timestamp` | string | Wow timestamp. |
| `[].total_wows_in_movie` | number | Total wows in the movie. |
| `[].video` | object | Video URLs by resolution. |
| `[].year` | number | Release year. |

## Native endpoint

Through the native Owen Wilson Wow API API, this operation is `GET /wows/random` (base URL `https://owen-wilson-wow-api.onrender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-wows.md) for the provider-specific parameters and requirements.

