# Postman: List Monitors

Retrieves all available monitors from Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-monitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-monitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/list-monitors/run', {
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
      "monitors": [
        {
          "active": true,
          "collectionUid": "string",
          "environmentUid": "string",
          "id": "string",
          "name": "Ava Chen",
          "uid": "string"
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
| `monitors[].active` | boolean |  |
| `monitors[].collectionUid` | string |  |
| `monitors[].environmentUid` | string |  |
| `monitors[].id` | string |  |
| `monitors[].name` | string |  |
| `monitors[].uid` | string |  |

## Native endpoint

Through the native Postman API, this operation is `GET /monitors` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-monitors.md) for the provider-specific parameters and requirements.

