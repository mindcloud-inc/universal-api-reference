# Time Doctor: List Categories

Retrieves productivity categories from Time Doctor.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Time Doctor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/list-categories/run', {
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
      "entity": "string",
      "id": "string",
      "name": "Ava Chen",
      "scope": "string",
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entity` | string |  |
| `id` | string |  |
| `name` | string |  |
| `scope` | string |  |
| `score` | number |  |

## Native endpoint

Through the native Time Doctor API, this operation is `GET /api/1.0/categories` (base URL `https://api2.timedoctor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

