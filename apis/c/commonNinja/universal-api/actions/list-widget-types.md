# Common Ninja: List Widget Types

Retrieves widget types from Common Ninja.

```
POST https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/list-widget-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Common Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/list-widget-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/list-widget-types/run', {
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
| `fields` | string | no | Comma-separated list of fields to include in the response. |
| `limit` | number | no | Maximum number of widget types to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docs": [
        {}
      ],
      "limit": 1,
      "nextPage": 1,
      "page": 1,
      "pages": 1,
      "prevPage": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docs` | array<object> |  |
| `limit` | number |  |
| `nextPage` | number |  |
| `page` | number |  |
| `pages` | number |  |
| `prevPage` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Common Ninja API, this operation is `GET /widget-types` (base URL `https://api.commoninja.com/platform/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-widget-types.md) for the provider-specific parameters and requirements.

