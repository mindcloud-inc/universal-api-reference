# RingCentral: Get Call Queue

Retrieves a call queue from a RingCentral account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-queue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RingCentral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-queue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-call-queue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes |  |
| `groupId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extensionNumber": "string",
      "id": "string",
      "members": [
        {}
      ],
      "name": "Ava Chen",
      "type": "string",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extensionNumber` | string |  |
| `id` | string |  |
| `members` | array<object> |  |
| `name` | string |  |
| `type` | string |  |
| `uri` | string |  |

## Native endpoint

Through the native RingCentral API, this operation is `GET restapi/v1.0/account/:accountId/call-queues/:groupId` (base URL `https://platform.ringcentral.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-queue.md) for the provider-specific parameters and requirements.

