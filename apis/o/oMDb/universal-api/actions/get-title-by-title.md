# OMDb: Get Title by Title

Retrieves title details from OMDb by title.

```
POST https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-title-by-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OMDb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-title-by-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/get-title-by-title/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Movie, series, or episode title to look up. |
| `year` | number | no | Release year to narrow the title lookup. |
| `type` | list | no | Restrict the lookup to a movie, series, or episode. One of: `episode`, `movie`, `series`. |
| `plot` | list | no | Return the short or full plot. One of: `full`, `short`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Actors": "string",
      "Awards": "string",
      "BoxOffice": "string",
      "Country": "string",
      "Director": "string",
      "DVD": "string",
      "Episode": "string",
      "Genre": "string",
      "imdbID": "string",
      "imdbRating": "string",
      "imdbVotes": "string",
      "Language": "string",
      "Metascore": "string",
      "Plot": "string",
      "Poster": "string",
      "Production": "string",
      "Rated": "string",
      "Ratings": [
        {}
      ],
      "Released": "string",
      "Response": "string",
      "Runtime": "string",
      "Season": "string",
      "seriesID": "string",
      "Title": "string",
      "totalSeasons": "string",
      "Type": "string",
      "Website": "string",
      "Writer": "string",
      "Year": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Actors` | string |  |
| `Awards` | string |  |
| `BoxOffice` | string |  |
| `Country` | string |  |
| `Director` | string |  |
| `DVD` | string |  |
| `Episode` | string |  |
| `Genre` | string |  |
| `imdbID` | string |  |
| `imdbRating` | string |  |
| `imdbVotes` | string |  |
| `Language` | string |  |
| `Metascore` | string |  |
| `Plot` | string |  |
| `Poster` | string |  |
| `Production` | string |  |
| `Rated` | string |  |
| `Ratings` | array<object> |  |
| `Released` | string |  |
| `Response` | string |  |
| `Runtime` | string |  |
| `Season` | string |  |
| `seriesID` | string |  |
| `Title` | string |  |
| `totalSeasons` | string |  |
| `Type` | string |  |
| `Website` | string |  |
| `Writer` | string |  |
| `Year` | string |  |

## Native endpoint

Through the native OMDb API, this operation is `GET /` (base URL `https://www.omdbapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-title-by-title.md) for the provider-specific parameters and requirements.

