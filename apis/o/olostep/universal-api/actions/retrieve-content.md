# Olostep: Retrieve Content

Retrieves content by retrieve ID from Olostep.

```
POST https://connect.mindcloud.co/v2/universal/apps/olostep/actions/retrieve-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Olostep `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olostep/actions/retrieve-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "retrieveId": "ret_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/olostep/actions/retrieve-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "retrieveId": "ret_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `retrieveId` | string | yes | Retrieve ID from a crawl page, scrape, or batch item response. Example: `ret_123`. |
| `formats[]` | array<string> | no | Optional formats to return. Choose one or more of html, markdown, or json. If omitted, all available formats are returned. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "htmlContent": {},
      "htmlHostedUrl": {},
      "jsonContent": {},
      "jsonHostedUrl": {},
      "markdownContent": "string",
      "markdownHostedUrl": "https://example.com",
      "networkCalls": {},
      "screenshotHostedUrl": {},
      "sizeExceeded": true,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `htmlContent` | object |  |
| `htmlHostedUrl` | object |  |
| `jsonContent` | object |  |
| `jsonHostedUrl` | object |  |
| `markdownContent` | string |  |
| `markdownHostedUrl` | string |  |
| `networkCalls` | object |  |
| `screenshotHostedUrl` | object |  |
| `sizeExceeded` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Olostep API, this operation is `GET /v1/retrieve` (base URL `https://api.olostep.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-content.md) for the provider-specific parameters and requirements.

