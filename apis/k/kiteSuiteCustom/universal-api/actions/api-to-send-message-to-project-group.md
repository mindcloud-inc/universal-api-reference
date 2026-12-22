# Kite Suite: Api to send message to Project Group



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/api-to-send-message-to-project-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/api-to-send-message-to-project-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {},
    "conversationID": "string",
    "message": "string",
    "taggedMessage": "string",
    "taggedUsers[]": [
      "string"
    ],
    "files[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/api-to-send-message-to-project-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {},
      "conversationID": "string",
      "message": "string",
      "taggedMessage": "string",
      "taggedUsers[]": ["string"],
      "files[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | yes | Request body |
| `conversationID` | string | yes |  |
| `message` | string | yes |  |
| `taggedMessage` | string | yes |  |
| `taggedUsers[]` | array | yes |  |
| `files[]` | array | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Kite Suite API returns.

## Native endpoint

Through the native Kite Suite API, this operation is `POST /api/v1/chat` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/api-to-send-message-to-project-group.md) for the provider-specific parameters and requirements.

