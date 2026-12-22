# TLY Link Shortener: Get OneLink Stats

Retrieves stats for a OneLink in TLY Link Shortener.

```
POST https://connect.mindcloud.co/v2/universal/apps/tLYLinkShortener/actions/get-one-link-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TLY Link Shortener `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tLYLinkShortener/actions/get-one-link-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shortUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tLYLinkShortener/actions/get-one-link-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shortUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shortUrl` | string | yes | The OneLink short URL to retrieve stats for. |
| `startDate` | date | no | Optional UTC start date for the stats window. |
| `endDate` | date | no | Optional UTC end date for the stats window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browsers": [
        "string"
      ],
      "cities": [
        "string"
      ],
      "clicks": 1,
      "countries": [
        "string"
      ],
      "daily_clicks": [
        "string"
      ],
      "data": {},
      "link_clicks": [
        "https://example.com"
      ],
      "platforms": [
        "string"
      ],
      "referrers": [
        "string"
      ],
      "total_qr_scans": 1,
      "unique_clicks": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browsers` | array |  |
| `cities` | array |  |
| `clicks` | number |  |
| `countries` | array |  |
| `daily_clicks` | array |  |
| `data` | object |  |
| `link_clicks` | array |  |
| `platforms` | array |  |
| `referrers` | array |  |
| `total_qr_scans` | number |  |
| `unique_clicks` | number |  |

## Native endpoint

Through the native TLY Link Shortener API, this operation is `GET /api/v1/onelink/stats` (base URL `https://api.t.ly`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-one-link-stats.md) for the provider-specific parameters and requirements.

