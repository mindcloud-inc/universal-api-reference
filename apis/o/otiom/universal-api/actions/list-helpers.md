# Otiom: List Helpers

Retrieves helpers from Otiom.

```
POST https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-helpers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Otiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-helpers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-helpers/run', {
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
      "alias": "string",
      "avatar": "string",
      "email": "ava@example.com",
      "helper_for_otiom_user_ids": [
        "string"
      ],
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `avatar` | string |  |
| `email` | string |  |
| `helper_for_otiom_user_ids` | array |  |
| `id` | number |  |

## Native endpoint

Through the native Otiom API, this operation is `GET /api/helpers/` (base URL `https://api.otiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-helpers.md) for the provider-specific parameters and requirements.

