# PageVitals: Get Page



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page/run', {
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
| `websiteId` | string | yes | The internal ID of the website. |
| `pageId` | string | yes | The internal ID of the page. |
| `device` | string | yes | The device profile to query, such as desktop or mobile. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "device": "string",
      "id": "string",
      "latestMetrics": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `device` | string |  |
| `id` | string |  |
| `latestMetrics` | object |  |
| `url` | string |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/pages/:pageId` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page.md) for the provider-specific parameters and requirements.

