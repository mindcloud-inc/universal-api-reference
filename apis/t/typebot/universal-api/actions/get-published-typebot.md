# Typebot: Get Published Typebot



```
POST https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-published-typebot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-published-typebot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typebotId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-published-typebot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typebotId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typebotId` | string | yes | The Typebot ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "events": [
        {
          "graphCoordinates": {
            "x": 1,
            "y": 1
          },
          "id": "string",
          "type": "string"
        }
      ],
      "id": "string",
      "lastActivityAt": "2026-05-07T12:00:00.000Z",
      "settings": {
        "general": {
          "isBrandingEnabled": true
        }
      },
      "typebotId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `events[].graphCoordinates.x` | number |  |
| `events[].graphCoordinates.y` | number |  |
| `events[].id` | string |  |
| `events[].type` | string |  |
| `id` | string |  |
| `lastActivityAt` | date |  |
| `settings.general.isBrandingEnabled` | boolean |  |
| `typebotId` | string |  |
| `updatedAt` | date |  |
| `version` | string |  |

## Native endpoint

Through the native Typebot API, this operation is `GET /v1/typebots/:typebotId/publishedTypebot` (base URL `https://app.typebot.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-published-typebot.md) for the provider-specific parameters and requirements.

