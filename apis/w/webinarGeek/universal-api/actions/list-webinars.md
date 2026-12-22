# WebinarGeek: List Webinars



```
POST https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-webinars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebinarGeek `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-webinars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-webinars/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "archived": true,
      "createdAt": 1,
      "id": 1,
      "language": "string",
      "ondemand": true,
      "title": "string",
      "url": "https://example.com",
      "viewWithoutRegistrationUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdAt` | number |  |
| `id` | number |  |
| `language` | string |  |
| `ondemand` | boolean |  |
| `title` | string |  |
| `url` | string |  |
| `viewWithoutRegistrationUrl` | string |  |

## Native endpoint

Through the native WebinarGeek API, this operation is `GET /webinars` (base URL `https://app.webinargeek.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-webinars.md) for the provider-specific parameters and requirements.

