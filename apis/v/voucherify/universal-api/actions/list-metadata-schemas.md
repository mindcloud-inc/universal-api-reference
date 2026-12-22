# Voucherify: List Metadata Schemas

Retrieves a list of metadata schemas from Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-metadata-schemas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-metadata-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-metadata-schemas/run', {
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
      "dataRef": "string",
      "object": "string",
      "schemas": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataRef` | string |  |
| `object` | string |  |
| `schemas` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native Voucherify API, this operation is `GET /metadata-schemas` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-metadata-schemas.md) for the provider-specific parameters and requirements.

