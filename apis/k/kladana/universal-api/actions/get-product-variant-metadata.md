# Kladana: Get Product Variant Metadata

Retrieves product variant metadata from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product-variant-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product-variant-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product-variant-metadata/run', {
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
      "attributes": [
        {}
      ],
      "characteristics": [
        {}
      ],
      "createShared": true,
      "meta": {},
      "states": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | array<object> | Custom variant attributes. |
| `characteristics` | array<object> | Variant characteristic metadata. |
| `createShared` | boolean | Default shared-creation setting. |
| `meta` | object | Variant metadata reference. |
| `states` | array<object> | Available states. |

## Native endpoint

Through the native Kladana API, this operation is `GET /entity/variant/metadata` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-variant-metadata.md) for the provider-specific parameters and requirements.

