# Assembly.com: Create Message Channel

Creates a message channel in Assembly.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/create-message-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Assembly.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/create-message-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "membershipType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/create-message-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "membershipType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `membershipType` | string | yes | The type of membership this channel is associated with. |
| `clientId` | string | no | The id of the client this channel is for. |
| `companyId` | string | no | The id of the company this channel belongs to. |
| `memberIds[]` | array<string> | no | The client IDs to add to a group channel. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `membershipEntityId` | string | no | Deprecated. Use clientId and companyId instead. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Assembly.com API returns.

## Native endpoint

Through the native Assembly.com API, this operation is `POST /message-channels` (base URL `https://api.assembly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-message-channel.md) for the provider-specific parameters and requirements.

