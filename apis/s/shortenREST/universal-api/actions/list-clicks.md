# Shorten.REST: List Clicks

Retrieves raw click data from Shorten.REST.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-clicks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shorten.REST `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-clicks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-clicks/run', {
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
      "alias": "string",
      "aliasId": "string",
      "browser": "string",
      "country": "string",
      "createdAt": 1,
      "destination": "string",
      "domain": "string",
      "os": "string",
      "referrer": "string",
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string | Alias that received the click. |
| `aliasId` | string | Unique alias identifier. |
| `browser` | string | Detected browser. |
| `country` | string | ISO alpha-2 country code when available. |
| `createdAt` | number | Click timestamp in milliseconds. |
| `destination` | string | Resolved destination URL. |
| `domain` | string | Domain used for the short link. |
| `os` | string | Detected operating system. |
| `referrer` | string | HTTP referrer when present. |
| `userAgent` | string | Raw user agent string. |

## Native endpoint

Through the native Shorten.REST API, this operation is `GET /clicks` (base URL `https://api.shorten.rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-clicks.md) for the provider-specific parameters and requirements.

