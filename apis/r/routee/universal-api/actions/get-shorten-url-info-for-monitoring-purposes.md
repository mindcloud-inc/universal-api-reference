# Routee: Get shorten URL info for monitoring purposes

Retrieves shortened URL monitoring details from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-shorten-url-info-for-monitoring-purposes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-shorten-url-info-for-monitoring-purposes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "{trackingId}": "string",
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-shorten-url-info-for-monitoring-purposes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "{trackingId}": "string",
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `{trackingId}` | string | yes | The unique traking id of a shorten URL |
| `trackingId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackUrl": "https://example.com",
      "createdAt": "string",
      "expirationDate": "string",
      "link": "https://example.com",
      "longUrl": "https://example.com",
      "name": "Ava Chen",
      "tags": {
        "tag1": "string",
        "tag2": "string"
      },
      "trackingId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | string |  |
| `createdAt` | string |  |
| `expirationDate` | string |  |
| `link` | string |  |
| `longUrl` | string |  |
| `name` | string |  |
| `tags` | object |  |
| `tags.tag1` | string |  |
| `tags.tag2` | string |  |
| `trackingId` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /shorten/:trackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shorten-url-info-for-monitoring-purposes.md) for the provider-specific parameters and requirements.

