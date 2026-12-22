# Sendblue: Delete Message

Soft deletes a message from Sendblue.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendblue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageHandle": "13bb119a-d6c4-45b9-b8cd-54a6b8be0965"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageHandle": "13bb119a-d6c4-45b9-b8cd-54a6b8be0965"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageHandle` | string | yes | Message handle to delete. Example: `13bb119a-d6c4-45b9-b8cd-54a6b8be0965`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |

## Native endpoint

Through the native Sendblue API, this operation is `DELETE /api/message/:message_handle` (base URL `https://api.sendblue.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-message.md) for the provider-specific parameters and requirements.

