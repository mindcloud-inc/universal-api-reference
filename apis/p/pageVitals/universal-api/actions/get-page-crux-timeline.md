# PageVitals: Get Page CrUX Timeline



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-crux-timeline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-crux-timeline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "pageId": "string",
    "device": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-crux-timeline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "pageId": "string",
      "device": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes |  |
| `pageId` | string | yes |  |
| `device` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cls": 1,
      "count": 1,
      "date": "string",
      "fcp": 1,
      "fid": 1,
      "inp": 1,
      "lcp": 1,
      "passed": 1,
      "rtt": 1,
      "ttfb": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cls` | number |  |
| `count` | number |  |
| `date` | string |  |
| `fcp` | number |  |
| `fid` | number |  |
| `inp` | number |  |
| `lcp` | number |  |
| `passed` | number |  |
| `rtt` | number |  |
| `ttfb` | number |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/pages/:pageId/crux` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-crux-timeline.md) for the provider-specific parameters and requirements.

