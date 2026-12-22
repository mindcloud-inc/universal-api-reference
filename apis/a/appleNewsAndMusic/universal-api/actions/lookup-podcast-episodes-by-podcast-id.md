# Apple News and Music: Lookup Podcast Episodes by Podcast ID

Retrieves podcast episodes from Apple's catalog by podcast ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/lookup-podcast-episodes-by-podcast-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apple News and Music `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/lookup-podcast-episodes-by-podcast-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/lookup-podcast-episodes-by-podcast-id/run', {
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
| `id` | string | yes | Apple podcast identifier to expand into episode results. |
| `entity` | string | no | Fixed Apple lookup entity. Default: `podcastEpisode`. |
| `limit` | string | no | Maximum number of episode results to return. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amgArtistId": 1,
      "artistId": 1,
      "artistLinkUrl": "https://example.com",
      "artistName": "Ava Chen",
      "artworkUrl100": "https://example.com",
      "averageUserRating": 1,
      "collectionId": 1,
      "collectionName": "Ava Chen",
      "collectionPrice": 1,
      "collectionViewUrl": "https://example.com",
      "currency": "string",
      "description": "string",
      "formattedPrice": "string",
      "kind": "string",
      "primaryGenreName": "Ava Chen",
      "releaseDate": "2026-05-07T12:00:00.000Z",
      "trackId": 1,
      "trackName": "Ava Chen",
      "trackPrice": 1,
      "trackViewUrl": "https://example.com",
      "userRatingCount": 1,
      "wrapperType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amgArtistId` | number | AllMusic artist identifier when Apple includes it. |
| `artistId` | number | Apple artist identifier. |
| `artistLinkUrl` | string | Apple URL for the artist page. |
| `artistName` | string | Artist or creator name. |
| `artworkUrl100` | string | 100x100 artwork image URL. |
| `averageUserRating` | number | Average user rating when available. |
| `collectionId` | number | Apple collection identifier. |
| `collectionName` | string | Album, playlist, or collection title. |
| `collectionPrice` | number | Collection price when Apple includes one. |
| `collectionViewUrl` | string | Apple URL for the collection page. |
| `currency` | string | Currency code for catalog pricing. |
| `description` | string | Item description or summary text. |
| `formattedPrice` | string | Formatted price label for books and similar items. |
| `kind` | string | Apple catalog item kind such as song, album, podcast, or ebook. |
| `primaryGenreName` | string | Primary Apple genre name. |
| `releaseDate` | date | Release or publish date. |
| `trackId` | number | Apple track or item identifier. |
| `trackName` | string | Track, episode, or item title. |
| `trackPrice` | number | Track price when Apple includes one. |
| `trackViewUrl` | string | Apple URL for the specific item page. |
| `userRatingCount` | number | Number of ratings when available. |
| `wrapperType` | string | Apple wrapper type for the returned catalog item. |

## Native endpoint

Through the native Apple News and Music API, this operation is `GET https://itunes.apple.com/lookup` (base URL `https://itunes.apple.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-podcast-episodes-by-podcast-id.md) for the provider-specific parameters and requirements.

