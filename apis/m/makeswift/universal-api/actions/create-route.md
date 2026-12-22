# Makeswift: Create Route



```
POST https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/create-route/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Makeswift `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/create-route/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "pathname": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/create-route/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string",
      "pathname": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | Site ID where the route will be created. |
| `pathname` | string | yes | Route pathname (for example /new-route). |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skipValidation` | boolean | no | Skip route conflict validation when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "object": "string",
      "pathname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `object` | string |  |
| `pathname` | string |  |

## Native endpoint

Through the native Makeswift API, this operation is `POST /v2/routes` (base URL `https://api.makeswift.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-route.md) for the provider-specific parameters and requirements.

