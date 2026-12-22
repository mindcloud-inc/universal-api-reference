# ScrapeOps: List Browser Headers

Retrieves fake browser headers from ScrapeOps.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeOps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run', {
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
| `numResults` | number | no | How many browser headers to return |
| `mobile` | boolean | no | Return mobile browser headers only when true |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accept": "string",
      "acceptEncoding": "string",
      "acceptLanguage": "string",
      "secChUa": "string",
      "secChUaMobile": "string",
      "secChUaPlatform": "string",
      "secFetchDest": "string",
      "secFetchMode": "string",
      "secFetchSite": "string",
      "secFetchUser": "string",
      "upgradeInsecureRequests": "string",
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accept` | string |  |
| `acceptEncoding` | string |  |
| `acceptLanguage` | string |  |
| `secChUa` | string |  |
| `secChUaMobile` | string |  |
| `secChUaPlatform` | string |  |
| `secFetchDest` | string |  |
| `secFetchMode` | string |  |
| `secFetchSite` | string |  |
| `secFetchUser` | string |  |
| `upgradeInsecureRequests` | string |  |
| `userAgent` | string |  |

## Native endpoint

Through the native ScrapeOps API, this operation is `GET /browser-headers` (base URL `http://headers.scrapeops.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-browser-headers.md) for the provider-specific parameters and requirements.

