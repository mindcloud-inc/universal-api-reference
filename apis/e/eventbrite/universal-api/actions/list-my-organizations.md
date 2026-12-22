# Eventbrite: List My Organizations

Retrieves your organizations from Eventbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-my-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-my-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-my-organizations/run', {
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
      "created": "string",
      "id": "string",
      "imageId": {},
      "locale": {},
      "name": "Ava Chen",
      "parentId": {},
      "type": "string",
      "vertical": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `id` | string |  |
| `imageId` | object |  |
| `locale` | object |  |
| `name` | string |  |
| `parentId` | object |  |
| `type` | string |  |
| `vertical` | string |  |

## Native endpoint

Through the native Eventbrite API, this operation is `GET /users/me/organizations/` (base URL `https://www.eventbriteapi.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-my-organizations.md) for the provider-specific parameters and requirements.

