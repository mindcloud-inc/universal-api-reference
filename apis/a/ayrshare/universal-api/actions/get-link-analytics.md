# Ayrshare: Get Link Analytics

Retrieves short link analytics from Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-link-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-link-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-link-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Ayrshare short link ID to retrieve analytics for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "code": 1,
      "countries": [
        {}
      ],
      "id": "string",
      "message": "string",
      "referrers": [
        {}
      ],
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number | Total click count. |
| `code` | number | Ayrshare error code. |
| `countries` | array<object> | Click country breakdown. |
| `id` | string | Short link ID. |
| `message` | string | Analytics or error message. |
| `referrers` | array<object> | Click referrer breakdown. |
| `status` | string | Response status. |
| `url` | string | Destination URL. |

## Native endpoint

Through the native Ayrshare API, this operation is `GET /links/:id` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-analytics.md) for the provider-specific parameters and requirements.

