# Pabbly Hook: Delete Connections



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/delete-connections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Hook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/delete-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionIds[]": "conn_bdafbe30d2f04625822304af01e8216e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/delete-connections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionIds[]": "conn_bdafbe30d2f04625822304af01e8216e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionIds[]` | array<string> | yes | Connection IDs to move to trash. Example: `conn_bdafbe30d2f04625822304af01e8216e`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "movedToTrash": 1,
      "permanentlyDeleted": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Pabbly Hook connection deletion confirmation message. |
| `movedToTrash` | number | Number of connections moved to trash. |
| `permanentlyDeleted` | number | Number of connections permanently deleted. |

## Native endpoint

Through the native Pabbly Hook API, this operation is `DELETE /api/v1/connections` (base URL `https://hook.pabbly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-connections.md) for the provider-specific parameters and requirements.

