# Gift Up: Create Item Group



```
POST https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/create-item-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gift Up `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/create-item-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/create-item-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `description` | string | no |  |
| `sortOrder` | number | no | Default: `0`. |
| `autoExpand` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoExpand": true,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "sortOrder": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoExpand` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `sortOrder` | number |  |

## Native endpoint

Through the native Gift Up API, this operation is `POST /groups` (base URL `https://api.giftup.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-item-group.md) for the provider-specific parameters and requirements.

