# Marketing Master IO: List Facebook Pages

Retrieves imported Facebook pages from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-facebook-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-facebook-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-facebook-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `enabled` | string | no | Set to 1 for enabled pages or 0 for disabled pages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_token": "string",
      "enabled": true,
      "facebook_user": "string",
      "id": "string",
      "page_id": "string",
      "page_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_token` | string |  |
| `enabled` | boolean |  |
| `facebook_user` | string |  |
| `id` | string |  |
| `page_id` | string |  |
| `page_name` | string |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/facebook_pages` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-facebook-pages.md) for the provider-specific parameters and requirements.

