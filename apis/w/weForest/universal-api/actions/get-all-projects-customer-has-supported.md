# WeForest: Get all projects customer has supported

Retrieves all supported projects for a customer in WeForest.

```
POST https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-all-projects-customer-has-supported/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeForest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-all-projects-customer-has-supported/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-all-projects-customer-has-supported/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Customer identifier from WeForest. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": 1,
      "imageUrl": "https://example.com",
      "name": "Ava Chen",
      "price": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | number |  |
| `imageUrl` | string |  |
| `name` | string |  |
| `price` | number |  |

## Native endpoint

Through the native WeForest API, this operation is `GET /customers/:id/projects` (base URL `https://api.weforest.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-projects-customer-has-supported.md) for the provider-specific parameters and requirements.

