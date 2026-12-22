# OTO: Create Brand

Creates a new brand in OTO.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/create-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/create-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storeName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/create-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storeName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storeName` | string | yes | Brand or storefront name to create. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientStoreId": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientStoreId` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native OTO API, this operation is `POST /createBrand` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-brand.md) for the provider-specific parameters and requirements.

