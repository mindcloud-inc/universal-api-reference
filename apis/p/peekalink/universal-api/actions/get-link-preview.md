# Peekalink: Get a Link Preview

Retrieves a link preview from Peekalink.

```
POST https://connect.mindcloud.co/v2/universal/apps/peekalink/actions/get-link-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Peekalink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peekalink/actions/get-link-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "https://www.peekalink.io/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peekalink/actions/get-link-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "https://www.peekalink.io/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link` | string | yes | The URL to preview. Example: `https://www.peekalink.io/`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "domain": "string",
      "icon": {},
      "id": 1,
      "image": {},
      "ok": true,
      "page": {},
      "redirected": true,
      "requestId": "string",
      "size": 1,
      "status": 1,
      "title": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `domain` | string |  |
| `icon` | object |  |
| `id` | number |  |
| `image` | object |  |
| `ok` | boolean |  |
| `page` | object |  |
| `redirected` | boolean |  |
| `requestId` | string |  |
| `size` | number |  |
| `status` | number |  |
| `title` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Peekalink API, this operation is `POST /` (base URL `https://api.peekalink.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-preview.md) for the provider-specific parameters and requirements.

