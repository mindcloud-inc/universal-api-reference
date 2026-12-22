# Los Angeles Times: List Entertainment and Arts Stories

Retrieves Los Angeles Times entertainment and arts stories.

```
POST https://connect.mindcloud.co/v2/universal/apps/losAngelesTimes/actions/list-entertainment-and-arts-stories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Los Angeles Times `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/losAngelesTimes/actions/list-entertainment-and-arts-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/losAngelesTimes/actions/list-entertainment-and-arts-stories/run', {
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
      "content:encoded": {},
      "dc:creator": "string",
      "description": {},
      "guid": "string",
      "link": "https://example.com",
      "media:content": {},
      "pubDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content:encoded` | object |  |
| `dc:creator` | string |  |
| `description` | object |  |
| `guid` | string |  |
| `link` | string |  |
| `media:content` | object |  |
| `pubDate` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Los Angeles Times API, this operation is `GET /entertainment-arts/rss2.0.xml` (base URL `https://www.latimes.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entertainment-and-arts-stories.md) for the provider-specific parameters and requirements.

