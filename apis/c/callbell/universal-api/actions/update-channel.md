# Callbell: Update Channel

Updates an existing channel in Callbell.

```
POST https://connect.mindcloud.co/v2/universal/apps/callbell/actions/update-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Callbell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callbell/actions/update-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callbell/actions/update-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | no | New title for the channel. |
| `uuid` | string | yes | Unique identifier of the channel to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "discardedAt": "string",
      "main": true,
      "title": "string",
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discardedAt` | string |  |
| `main` | boolean |  |
| `title` | string |  |
| `type` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Callbell API, this operation is `PATCH /channels/:uuid` (base URL `https://api.callbell.eu/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-channel.md) for the provider-specific parameters and requirements.

