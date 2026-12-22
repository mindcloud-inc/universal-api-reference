# Spoonacular Food: Get Wine Pairing

Retrieves wine pairings from Spoonacular Food for a dish.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-wine-pairing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Food `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-wine-pairing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "food": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-wine-pairing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "food": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `food` | string | yes | Dish, cuisine, or ingredient to pair with wine. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pairedWines": [
        "string"
      ],
      "pairingText": "string",
      "productMatches": [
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
| `pairedWines` | array<string> |  |
| `pairingText` | string |  |
| `productMatches` | array<object> |  |

## Native endpoint

Through the native Spoonacular Food API, this operation is `GET /food/wine/pairing` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wine-pairing.md) for the provider-specific parameters and requirements.

