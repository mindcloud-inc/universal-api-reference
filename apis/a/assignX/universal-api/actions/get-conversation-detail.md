# AssignX: Get Conversation Detail

Retrieves detailed conversation data from AssignX.

```
POST https://connect.mindcloud.co/v2/universal/apps/assignX/actions/get-conversation-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssignX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assignX/actions/get-conversation-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "cid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assignX/actions/get-conversation-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "cid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The AssignX agent identifier. |
| `cid` | string | yes | The AssignX conversation identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `totalPages` | number |  |

## Native endpoint

Through the native AssignX API, this operation is `GET agents/:id/conversations/:cid` (base URL `https://api.agentx.so/api/v1/access/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-detail.md) for the provider-specific parameters and requirements.

