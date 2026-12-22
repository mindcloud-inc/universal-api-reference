# Cloud BOT: Get Bot Details

Retrieves bot details from Cloud BOT.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/get-bot-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud BOT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/get-bot-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicId": "string",
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/get-bot-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicId": "string",
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicId` | string | yes | Public ID of API |
| `botId` | string | yes | BOT ID |
| `properties` | string | no | Comma-separated extra bot detail fields |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "description": "string",
      "icon": "string",
      "id": "string",
      "input": {},
      "lastModified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "output": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Response status code |
| `created` | date | BOT created date |
| `creator` | string | BOT author |
| `description` | string | BOT description |
| `icon` | string | BOT icon data URL |
| `id` | string | BOT ID |
| `input` | object | BOT input definition |
| `lastModified` | date | BOT updated date |
| `name` | string | BOT name |
| `output` | object | BOT output definition |

## Native endpoint

Through the native Cloud BOT API, this operation is `GET /:public_id/bots/:bot_id` (base URL `https://api.c-bot.pro`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bot-details.md) for the provider-specific parameters and requirements.

