# Yeti Snow: List Sites



```
POST https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/list-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yeti Snow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/list-sites/run', {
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
| `page` | number | no | Page number for paginated site results. Example: `1`. |
| `search` | string | no | Filter sites by site name. Example: `Maple Street`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `archived` | boolean | no | Include archived sites when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "sites": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `sites` | object |  |

## Native endpoint

Through the native Yeti Snow API, this operation is `GET site/index` (base URL `https://sandbox_api.yetisoftware.com/api/en/public_access/1715`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sites.md) for the provider-specific parameters and requirements.

