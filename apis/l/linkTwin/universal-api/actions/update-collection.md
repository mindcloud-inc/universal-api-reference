# LinkTwin: Update Collection

Updates an existing collection in LinkTwin.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/update-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkTwin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/update-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/update-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Collection ID. |
| `name` | string | no | Collection name. |
| `slug` | string | no | Rotator slug. |
| `description` | string | no | Collection description. |
| `color` | string | no | Collection badge color in HEX. |
| `public` | boolean | no | Whether the collection is public. |
| `starred` | boolean | no | Whether the collection is starred. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection": "string",
      "color": "string",
      "description": "string",
      "error": 1,
      "id": 1,
      "list": "string",
      "public": true,
      "rotator": "string",
      "starred": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection` | string |  |
| `color` | string |  |
| `description` | string |  |
| `error` | number |  |
| `id` | number |  |
| `list` | string |  |
| `public` | boolean |  |
| `rotator` | string |  |
| `starred` | boolean |  |

## Native endpoint

Through the native LinkTwin API, this operation is `PUT /collection/:id/update` (base URL `https://linktw.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-collection.md) for the provider-specific parameters and requirements.

