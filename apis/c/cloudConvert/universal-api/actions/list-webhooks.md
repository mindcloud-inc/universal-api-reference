# CloudConvert: List Webhooks

Retrieves webhooks from your CloudConvert account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudConvert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/list-webhooks/run', {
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
| `filter.url` | string | no | Return only webhooks for a specific URL. |
| `perPage` | number | no | Number of webhooks per page. |
| `page` | number | no | Result page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "disabled": true,
      "events": [
        "string"
      ],
      "failing": true,
      "id": 1,
      "lastErrorAt": "2026-05-07T12:00:00.000Z",
      "lastResponseCode": "string",
      "links": {
        "self": "https://example.com"
      },
      "signingSecret": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `disabled` | boolean |  |
| `events` | array<string> |  |
| `failing` | boolean |  |
| `id` | number |  |
| `lastErrorAt` | date |  |
| `lastResponseCode` | string |  |
| `links.self` | string |  |
| `signingSecret` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native CloudConvert API, this operation is `GET /users/me/webhooks` (base URL `https://api.cloudconvert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

