# Nyckel: List Functions

Retrieves functions from Nyckel.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-functions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyckel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-functions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-functions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | no | Maximum number of functions to return. |
| `startIndex` | number | no | Zero-based function offset for pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "input": "string",
      "name": "Ava Chen",
      "output": "string",
      "projectId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `input` | string |  |
| `name` | string |  |
| `output` | string |  |
| `projectId` | string |  |

## Native endpoint

Through the native Nyckel API, this operation is `GET /functions` (base URL `https://www.nyckel.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-functions.md) for the provider-specific parameters and requirements.

