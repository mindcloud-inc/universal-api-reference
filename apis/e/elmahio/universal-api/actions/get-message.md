# elmah.io: Get Message

Retrieves a message from elmah.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a elmah.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "logId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "logId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the message to fetch. |
| `logId` | string | yes | The ID of the log containing the message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateTime": "string",
      "detail": "string",
      "id": "string",
      "severity": "string",
      "statusCode": 1,
      "title": "string",
      "titleTemplate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateTime` | string |  |
| `detail` | string |  |
| `id` | string |  |
| `severity` | string |  |
| `statusCode` | number |  |
| `title` | string |  |
| `titleTemplate` | string |  |

## Native endpoint

Through the native elmah.io API, this operation is `GET /v3/messages/:logId/:id` (base URL `https://api.elmah.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message.md) for the provider-specific parameters and requirements.

