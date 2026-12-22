# Calculoid: Get Geo IP



```
POST https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-geo-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-geo-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-geo-ip/run', {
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
      "code_2": "string",
      "code_3": "string",
      "id": "string",
      "is_eu": "string",
      "name": "Ava Chen",
      "phone_prefix": "string",
      "vat_percent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code_2` | string |  |
| `code_3` | string |  |
| `id` | string |  |
| `is_eu` | string |  |
| `name` | string |  |
| `phone_prefix` | string |  |
| `vat_percent` | string |  |

## Native endpoint

Through the native Calculoid API, this operation is `GET /geoIP/` (base URL `https://api.calculoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-geo-ip.md) for the provider-specific parameters and requirements.

