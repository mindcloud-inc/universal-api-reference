# Toodledo: List Saved Searches

Retrieves saved searches from Toodledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-saved-searches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toodledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-saved-searches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-saved-searches/run', {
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
      "bool": "string",
      "id": 1,
      "name": "Ava Chen",
      "search": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bool` | string | Root search boolean mode. |
| `id` | number | Saved search ID. |
| `name` | string | Saved search name. |
| `search` | object | Saved search rule payload. |

## Native endpoint

Through the native Toodledo API, this operation is `GET /tasks/search.php` (base URL `https://api.toodledo.com/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-saved-searches.md) for the provider-specific parameters and requirements.

