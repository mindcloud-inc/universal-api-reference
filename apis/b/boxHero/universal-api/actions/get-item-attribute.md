# BoxHero: Get Item Attribute

Retrieves an item attribute from BoxHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item-attribute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoxHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item-attribute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attrId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item-attribute/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "attrId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attrId` | number | yes | Unique identifier for the item attribute |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item": {
        "attr_name": "Ava Chen",
        "attr_type": "string",
        "id": 1,
        "rank": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item.attr_name` | string |  |
| `item.attr_type` | string |  |
| `item.id` | number |  |
| `item.rank` | number |  |

## Native endpoint

Through the native BoxHero API, this operation is `GET /v1/item-attrs/:attr_id` (base URL `https://rest.boxhero-app.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-attribute.md) for the provider-specific parameters and requirements.

