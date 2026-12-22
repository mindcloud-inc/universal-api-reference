# Hyperbrowser: Fetch Web Page



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/fetch-web-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperbrowser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/fetch-web-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/fetch-web-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the page to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "jobId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Fetched page payload, including metadata and markdown. |
| `jobId` | string | Fetch job identifier. |
| `status` | string | Job completion status. |

## Native endpoint

Through the native Hyperbrowser API, this operation is `POST /api/web/fetch` (base URL `https://api.hyperbrowser.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-web-page.md) for the provider-specific parameters and requirements.

