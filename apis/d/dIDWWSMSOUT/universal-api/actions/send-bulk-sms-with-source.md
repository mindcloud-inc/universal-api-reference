# DIDWW SMS OUT: Send Bulk SMS With Source

Creates bulk outbound SMS messages in DIDWW SMS OUT with a source DID.

```
POST https://connect.mindcloud.co/v2/universal/apps/dIDWWSMSOUT/actions/send-bulk-sms-with-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DIDWW SMS OUT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dIDWWSMSOUT/actions/send-bulk-sms-with-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "destinations": "string",
    "source": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dIDWWSMSOUT/actions/send-bulk-sms-with-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "destinations": "string",
      "source": "string",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `destinations` | string | yes | Comma-separated list of recipient numbers in E.164 format. |
| `source` | string | yes | Sender DID in E.164 format. |
| `content` | string | yes | SMS body text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "id": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.id` | string | Created bulk outbound message identifier. |
| `data.type` | string | JSON:API resource type. |

## Native endpoint

Through the native DIDWW SMS OUT API, this operation is `POST /bulk_outbound_messages` (base URL `https://us.sms-out.didww.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-bulk-sms-with-source.md) for the provider-specific parameters and requirements.

