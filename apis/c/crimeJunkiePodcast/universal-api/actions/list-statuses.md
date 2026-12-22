# Crime Junkie Podcast: List Statuses

Retrieves statuses from Crime Junkie Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/list-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crime Junkie Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/list-statuses/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "dateFloating": true,
      "key": "string",
      "name": "Ava Chen",
      "public": true,
      "queryable": true,
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateFloating` | boolean |  |
| `key` | string |  |
| `name` | string |  |
| `public` | boolean |  |
| `queryable` | boolean |  |
| `slug` | string |  |

## Native endpoint

Through the native Crime Junkie Podcast API, this operation is `GET /wp-json/wp/v2/statuses` (base URL `https://crimejunkiepodcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-statuses.md) for the provider-specific parameters and requirements.

