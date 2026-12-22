# Reamaze: List Channels



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-channels/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | string | no | `channel` with `email`, `facebook`, `twitter`, or `chat` will show only channels by the respective types. |
| `email` | string | no | `channel` with `email`, `facebook`, `twitter`, or `chat` will show only channels by the respective types. |
| `facebook` | string | no | `channel` with `email`, `facebook`, `twitter`, or `chat` will show only channels by the respective types. |
| `twitter` | string | no | `channel` with `email`, `facebook`, `twitter`, or `chat` will show only channels by the respective types. |
| `chat` | string | no | `channel` with `email`, `facebook`, `twitter`, or `chat` will show only channels by the respective types. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {}
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | array<object> |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Reamaze API, this operation is `GET /channels` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

