# Vadootv: Get all characters

Retrieves AI characters from Vadootv.

```
POST https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-all-characters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vadootv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-all-characters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-all-characters/run', {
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
      "": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "name": "Ava Chen",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> | Available AI character records. |
| `[].createdAt` | date | When the character was created. |
| `[].id` | number | Character ID. |
| `[].name` | string | Character display name. |
| `[].url` | string | Character image URL. |

## Native endpoint

Through the native Vadootv API, this operation is `GET /api/get_all_characters` (base URL `https://aiapi.vadoo.tv`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-characters.md) for the provider-specific parameters and requirements.

