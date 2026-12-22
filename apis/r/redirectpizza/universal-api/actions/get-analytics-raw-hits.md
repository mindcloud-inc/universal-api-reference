# redirect.pizza: Get Analytics Raw Hits



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-analytics-raw-hits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-analytics-raw-hits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-analytics-raw-hits/run', {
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
| `start` | string | no | Start date or timestamp for the analytics window. |
| `end` | string | no | End date or timestamp for the analytics window. |
| `query` | string | no | Filter expression for analytics results. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Cursor token for the next page of raw analytics results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browserName": "Ava Chen",
      "city": "string",
      "continent": "string",
      "continentName": "Ava Chen",
      "country": "string",
      "createdAt": "string",
      "destinationUrl": "https://example.com",
      "deviceType": "string",
      "fullUrl": "https://example.com",
      "id": 1,
      "ip": "string",
      "isCrawler": true,
      "method": "string",
      "operatingSystem": "string",
      "platform": "string",
      "redirectId": 1,
      "redirectType": "string",
      "referer": "string",
      "refererHost": "string",
      "scheme": "string",
      "subdivisionCode": "string",
      "subdivisionName": "Ava Chen",
      "tracking": true,
      "userAgent": "string",
      "wafBlocked": true,
      "wafRules": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browserName` | string |  |
| `city` | string |  |
| `continent` | string |  |
| `continentName` | string |  |
| `country` | string |  |
| `createdAt` | string |  |
| `destinationUrl` | string |  |
| `deviceType` | string |  |
| `fullUrl` | string |  |
| `id` | number |  |
| `ip` | string |  |
| `isCrawler` | boolean |  |
| `method` | string |  |
| `operatingSystem` | string |  |
| `platform` | string |  |
| `redirectId` | number |  |
| `redirectType` | string |  |
| `referer` | string |  |
| `refererHost` | string |  |
| `scheme` | string |  |
| `subdivisionCode` | string |  |
| `subdivisionName` | string |  |
| `tracking` | boolean |  |
| `userAgent` | string |  |
| `wafBlocked` | boolean |  |
| `wafRules` | array<string> |  |

## Native endpoint

Through the native redirect.pizza API, this operation is `GET /api/v1/analytics/raw` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analytics-raw-hits.md) for the provider-specific parameters and requirements.

