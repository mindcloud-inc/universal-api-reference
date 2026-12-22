# Salebot: Find Client IDs by Platform ID



```
POST https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-client-ids-by-platform-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-client-ids-by-platform-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "platformIds[]": [
      "string"
    ],
    "groupId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salebot/actions/find-client-ids-by-platform-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "platformIds[]": ["string"],
      "groupId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `platformIds[]` | array<string> | yes | Messenger platform IDs to resolve. |
| `groupId` | number | yes | Connected channel group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "createdAt": "string",
      "group": "string",
      "id": 1,
      "name": "Ava Chen",
      "platformId": "string",
      "tag": "string",
      "variables": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `createdAt` | string |  |
| `group` | string |  |
| `id` | number |  |
| `name` | string |  |
| `platformId` | string |  |
| `tag` | string |  |
| `variables` | object |  |

## Native endpoint

Through the native Salebot API, this operation is `POST /find_client_id_by_platform_id` (base URL `https://chatter.salebot.pro/api/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-client-ids-by-platform-id.md) for the provider-specific parameters and requirements.

