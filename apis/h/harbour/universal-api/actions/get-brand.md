# Harbour: Get Brand

Retrieves a specific brand from Harbour.

```
POST https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harbour `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "brand_id": "BRAND-AbCd"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "brand_id": "BRAND-AbCd"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `brand_id` | string | yes | Unique Harbour brand identifier. Example: `BRAND-AbCd`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | object |  |

## Native endpoint

Through the native Harbour API, this operation is `GET https://api.harbourshare.com/v1/organizations/brands/:brand_id` (base URL `https://api.myharbourshare.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brand.md) for the provider-specific parameters and requirements.

