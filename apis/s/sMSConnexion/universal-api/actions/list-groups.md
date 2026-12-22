# SMS Connexion: List Groups

Retrieves contact groups from SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-groups/run', {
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
      "createdAt": "string",
      "data": [
        "string"
      ],
      "id": 1,
      "name": "Ava Chen",
      "totalCost": 1,
      "totalOptouts": 1,
      "totalPhoneNumbers": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `data` | array |  |
| `id` | number |  |
| `name` | string |  |
| `totalCost` | number |  |
| `totalOptouts` | number |  |
| `totalPhoneNumbers` | number |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /groups` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

