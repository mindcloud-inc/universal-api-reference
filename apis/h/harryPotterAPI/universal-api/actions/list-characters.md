# Harry Potter API: List Characters



```
POST https://connect.mindcloud.co/v2/universal/apps/harryPotterAPI/actions/list-characters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harry Potter API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harryPotterAPI/actions/list-characters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harryPotterAPI/actions/list-characters/run', {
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
          "alive": true,
          "gender": "string",
          "house": "string",
          "id": "string",
          "image": "string",
          "name": "Ava Chen",
          "species": "string"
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
| `[]` | array<object> | Character records. |
| `[].alive` | boolean | alive |
| `[].gender` | string | gender |
| `[].house` | string | house |
| `[].id` | string | id |
| `[].image` | string | image |
| `[].name` | string | name |
| `[].species` | string | species |

## Native endpoint

Through the native Harry Potter API API, this operation is `GET /api/characters` (base URL `https://hp-api.onrender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-characters.md) for the provider-specific parameters and requirements.

