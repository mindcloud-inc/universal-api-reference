# Short.io: Get Link Statistics

Retrieves link statistics from Short.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Short.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | string | yes | Link ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browser": [
        {}
      ],
      "city": [
        {}
      ],
      "clickStatistics": {},
      "country": [
        {}
      ],
      "device": [
        {}
      ],
      "humanClicks": 1,
      "humanClicksChange": "string",
      "interval": {},
      "loading": true,
      "os": [
        {}
      ],
      "referer": [
        {}
      ],
      "social": [
        {}
      ],
      "totalClicks": 1,
      "totalClicksChange": "string",
      "utmCampaign": [
        {}
      ],
      "utmMedium": [
        {}
      ],
      "utmSource": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser` | array<object> |  |
| `city` | array<object> |  |
| `clickStatistics` | object |  |
| `country` | array<object> |  |
| `device` | array<object> |  |
| `humanClicks` | number |  |
| `humanClicksChange` | string |  |
| `interval` | object |  |
| `loading` | boolean |  |
| `os` | array<object> |  |
| `referer` | array<object> |  |
| `social` | array<object> |  |
| `totalClicks` | number |  |
| `totalClicksChange` | string |  |
| `utmCampaign` | array<object> |  |
| `utmMedium` | array<object> |  |
| `utmSource` | array<object> |  |

## Native endpoint

Through the native Short.io API, this operation is `GET https://statistics.short.io/statistics/link/:linkId` (base URL `https://api.short.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-statistics.md) for the provider-specific parameters and requirements.

