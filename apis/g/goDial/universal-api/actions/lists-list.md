# GoDial: List Contact Lists

Retrieves a list of contact lists from GoDial.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDial/actions/lists-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDial `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDial/actions/lists-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDial/actions/lists-list/run', {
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
      "callScript": "string",
      "companyId": "string",
      "id": "string",
      "indiamart": {},
      "name": "Ava Chen",
      "system": true,
      "teamsId": "string",
      "twillioAudioUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callScript` | string | Call script text. |
| `companyId` | string | Owning company identifier. |
| `id` | string | List identifier. |
| `indiamart` | object | IndiaMART integration settings. |
| `name` | string | List name. |
| `system` | boolean | Whether this is a system list. |
| `teamsId` | string | Owning team identifier. |
| `twillioAudioUrl` | string | Twilio audio URL. |

## Native endpoint

Through the native GoDial API, this operation is `GET /externals/lists/list` (base URL `https://enterprise.godial.cc/meta/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lists-list.md) for the provider-specific parameters and requirements.

