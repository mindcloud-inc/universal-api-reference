# Circle: Create Space

Creates a new space in Circle.

```
POST https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Circle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceGroupId": 1,
    "name": "Ava Chen",
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circle/actions/create-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceGroupId": 1,
      "name": "Ava Chen",
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceGroupId` | number | yes | Space group ID |
| `name` | string | yes | Space name |
| `slug` | string | yes | Space slug |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "space": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `space` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native Circle API, this operation is `POST /api/admin/v2/spaces` (base URL `https://{{credentials.subdomain}}.circle.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-space.md) for the provider-specific parameters and requirements.

