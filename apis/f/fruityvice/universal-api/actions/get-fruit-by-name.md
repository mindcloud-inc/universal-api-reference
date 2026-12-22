# Fruityvice: Get fruit by name



```
POST https://connect.mindcloud.co/v2/universal/apps/fruityvice/actions/get-fruit-by-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fruityvice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fruityvice/actions/get-fruit-by-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fruityvice/actions/get-fruit-by-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Fruityvice fruit name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "family": "string",
      "genus": "string",
      "id": 1,
      "name": "Ava Chen",
      "nutritions": {},
      "order": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `family` | string | Botanical family. |
| `genus` | string | Botanical genus. |
| `id` | number | Fruityvice fruit identifier. |
| `name` | string | Fruit name. |
| `nutritions` | object | Nutrients per 100 grams. |
| `order` | string | Botanical order. |

## Native endpoint

Through the native Fruityvice API, this operation is `GET /api/fruit/:name` (base URL `https://www.fruityvice.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fruit-by-name.md) for the provider-specific parameters and requirements.

