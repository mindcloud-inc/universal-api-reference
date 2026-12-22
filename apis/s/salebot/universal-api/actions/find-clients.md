# Salebot: Find Clients



```
POST https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | object | yes | Search expression object for Salebot variable lookup. |
| `searchIn` | string | no | Set to order to search deal variables instead of client variables. |
| `includeAll` | boolean | no | Require all query predicates to match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientIds": [
        1
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientIds` | array<number> |  |
| `status` | string |  |

## Native endpoint

Through the native Salebot API, this operation is `POST /find_clients` (base URL `https://chatter.salebot.pro/api/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-clients.md) for the provider-specific parameters and requirements.

