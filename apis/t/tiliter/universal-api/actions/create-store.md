# Tiliter: Create Store

Creates a store in the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/create-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/create-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storeIdPath": "string",
    "storeId": "string",
    "region": "string",
    "friendlyName": "Ava Chen",
    "country": "string",
    "areaCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/create-store/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storeIdPath": "string",
      "storeId": "string",
      "region": "string",
      "friendlyName": "Ava Chen",
      "country": "string",
      "areaCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storeIdPath` | string | yes | Store ID in the request path. |
| `storeId` | string | yes | Store ID in the request body. Must match Store ID Path. |
| `region` | string | yes |  |
| `friendlyName` | string | yes |  |
| `country` | string | yes |  |
| `areaCode` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "areaCode": "string",
      "country": "string",
      "friendlyName": "Ava Chen",
      "region": "string",
      "storeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `areaCode` | string |  |
| `country` | string |  |
| `friendlyName` | string |  |
| `region` | string |  |
| `storeId` | string |  |

## Native endpoint

Through the native Tiliter API, this operation is `POST /stores/:store_id` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-store.md) for the provider-specific parameters and requirements.

