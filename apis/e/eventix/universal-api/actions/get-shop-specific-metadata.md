# Eventix: Get attached Metadata of Shop

Retrieves metadata for an Eventix shop.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-shop-specific-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-shop-specific-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "shop-guid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-shop-specific-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guid": "shop-guid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guid` | string | yes | The guid of the Shop. Example: `shop-guid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auto_fill_facebook": "string",
      "copy_on_swap": true,
      "extra": "string",
      "guid": "string",
      "name": "Ava Chen",
      "shop_description": "string",
      "translatable": true,
      "translate_name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auto_fill_facebook` | string |  |
| `copy_on_swap` | boolean |  |
| `extra` | string |  |
| `guid` | string |  |
| `name` | string |  |
| `shop_description` | string |  |
| `translatable` | boolean |  |
| `translate_name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Eventix API, this operation is `GET /3.0.0/shop/:guid/metadata` (base URL `https://api.weeztix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shop-specific-metadata.md) for the provider-specific parameters and requirements.

