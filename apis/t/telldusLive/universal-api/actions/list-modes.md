# Telldus Live!: List Modes

Retrieves your modes from Telldus Live!.

```
POST https://connect.mindcloud.co/v2/universal/apps/telldusLive/actions/list-modes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Telldus Live! `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/telldusLive/actions/list-modes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/telldusLive/actions/list-modes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "builtIn": true,
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `builtIn` | boolean | Whether the mode is built in. |
| `id` | string | Mode ID. |
| `name` | string | Mode name. |

## Native endpoint

Through the native Telldus Live! API, this operation is `GET /json/modes/list` (base URL `https://pa-api.telldus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-modes.md) for the provider-specific parameters and requirements.

