# Tellephant: List incoming logs

Retrieves incoming message logs from Tellephant.

```
POST https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/list-incoming-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tellephant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/list-incoming-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "24-04-2026",
    "endDate": "24-04-2026"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/list-incoming-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "24-04-2026",
      "endDate": "24-04-2026"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date in DD-MM-YYYY format. Default: `24-04-2026`. Example: `24-04-2026`. |
| `endDate` | string | yes | End date in DD-MM-YYYY format. Default: `24-04-2026`. Example: `24-04-2026`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Optional page number for paginated log results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "contact_id": "string",
      "content_type": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "media_url": "https://example.com",
      "message_type": "string",
      "sender_name": "Ava Chen",
      "text": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `contact_id` | string |  |
| `content_type` | string |  |
| `created_at` | date |  |
| `id` | string |  |
| `media_url` | string |  |
| `message_type` | string |  |
| `sender_name` | string |  |
| `text` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native Tellephant API, this operation is `POST /v1/user/logs` (base URL `https://api.tellephant.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-incoming-logs.md) for the provider-specific parameters and requirements.

