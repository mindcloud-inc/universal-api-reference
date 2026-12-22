# TextingHouse: Get SMS Status By API Message ID

Retrieves TextingHouse SMS status by API message ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-sms-status-by-api-message-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TextingHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-sms-status-by-api-message-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiMessageId": "69ce97680efe00309a1ac7f7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-sms-status-by-api-message-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiMessageId": "69ce97680efe00309a1ac7f7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiMessageId` | string | yes | TextingHouse API message identifier returned by a send action. Example: `69ce97680efe00309a1ac7f7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rawResponse": "string",
      "statusCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rawResponse` | string | Plain-text response returned by TextingHouse. |
| `statusCode` | string | Current TextingHouse status code for the requested message. |

## Native endpoint

Through the native TextingHouse API, this operation is `POST /do` (base URL `https://api.textinghouse.com/http/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-status-by-api-message-id.md) for the provider-specific parameters and requirements.

