# Xkcd: Get Atom Feed

Retrieves the Atom comic feed from Xkcd.

```
POST https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xkcd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-atom-feed/run', {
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
      "entry": [
        {}
      ],
      "id": "string",
      "link": "https://example.com",
      "summary": "string",
      "title": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entry` | array<object> | Atom comic feed entries. |
| `id` | string | Atom feed or entry stable identifier. |
| `link` | string | Atom feed or entry link. |
| `summary` | string | Atom entry HTML summary. |
| `title` | string | Atom feed or entry title. |
| `updated` | string | Atom feed or entry updated timestamp. |

## Native endpoint

Through the native Xkcd API, this operation is `GET /atom.xml` (base URL `https://xkcd.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-atom-feed.md) for the provider-specific parameters and requirements.

