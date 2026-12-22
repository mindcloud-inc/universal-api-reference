# Slashdot: Get Developers Feed

Retrieves the Developers feed from Slashdot.

```
POST https://connect.mindcloud.co/v2/universal/apps/slashdot/actions/get-developers-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slashdot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slashdot/actions/get-developers-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slashdot/actions/get-developers-feed/run', {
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
      "dc:creator": "string",
      "dc:date": "2026-05-07T12:00:00.000Z",
      "dc:subject": "string",
      "description": "string",
      "link": "https://example.com",
      "slash:comments": "string",
      "slash:department": "string",
      "slash:hit_parade": "string",
      "slash:section": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dc:creator` | string |  |
| `dc:date` | date |  |
| `dc:subject` | string |  |
| `description` | string |  |
| `link` | string |  |
| `slash:comments` | string |  |
| `slash:department` | string |  |
| `slash:hit_parade` | string |  |
| `slash:section` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Slashdot API, this operation is `GET slashdotDevelopers` (base URL `https://rss.slashdot.org/Slashdot/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-developers-feed.md) for the provider-specific parameters and requirements.

