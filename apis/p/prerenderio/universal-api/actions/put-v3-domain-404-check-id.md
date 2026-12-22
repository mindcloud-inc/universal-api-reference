# Prerender.io: Update Domain 404 Check

Updates a domain 404 check in Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/put-v3-domain-404-check-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/put-v3-domain-404-check-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "enabled": true,
    "id": 1,
    "revisitInterval": 1,
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/put-v3-domain-404-check-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "enabled": true,
      "id": 1,
      "revisitInterval": 1,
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
| `enabled` | boolean | yes |  |
| `id` | number | yes |  |
| `revisitInterval` | number | yes |  |
| `url` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "domain": "string",
      "domainCheckSuccess": true,
      "googleIndexedUrlsCount": 1,
      "id": 1,
      "isEnabled": true,
      "lastCheckedAt": "string",
      "randomUrlCheckSuccess": true,
      "revisitInterval": 1,
      "type": "string",
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `domain` | string |  |
| `domainCheckSuccess` | boolean |  |
| `googleIndexedUrlsCount` | number |  |
| `id` | number |  |
| `isEnabled` | boolean |  |
| `lastCheckedAt` | string |  |
| `randomUrlCheckSuccess` | boolean |  |
| `revisitInterval` | number |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Prerender.io API, this operation is `PUT /v3/domain-404-check/{id}` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/put-v3-domain-404-check-id.md) for the provider-specific parameters and requirements.

