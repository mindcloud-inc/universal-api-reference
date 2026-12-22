# Crime Junkie Podcast: Get WordPress Namespace Info

Retrieves WordPress namespace information from Crime Junkie Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/get-wordpress-namespace-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crime Junkie Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/get-wordpress-namespace-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/get-wordpress-namespace-info/run', {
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
      "namespace": "Ava Chen",
      "routes": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `namespace` | string |  |
| `routes` | object |  |

## Native endpoint

Through the native Crime Junkie Podcast API, this operation is `GET /wp-json/wp/v2` (base URL `https://crimejunkiepodcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wordpress-namespace-info.md) for the provider-specific parameters and requirements.

