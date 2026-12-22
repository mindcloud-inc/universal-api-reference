# Cloudprinter.com: List Shipping Levels

Retrieves shipping levels from Cloudprinter.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-shipping-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudprinter.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-shipping-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-shipping-levels/run', {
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
      "name": "Ava Chen",
      "note": "string",
      "shipping_level": "string",
      "shipping_level_reference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `note` | string |  |
| `shipping_level` | string |  |
| `shipping_level_reference` | string |  |

## Native endpoint

Through the native Cloudprinter.com API, this operation is `POST /cloudcore/1.0/shipping/levels` (base URL `https://api.cloudprinter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipping-levels.md) for the provider-specific parameters and requirements.

