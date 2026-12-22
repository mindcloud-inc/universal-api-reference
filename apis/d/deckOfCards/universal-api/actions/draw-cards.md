# Deck of Cards: Draw Cards

Draws cards from a deck in Deck of Cards.

```
POST https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/draw-cards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deck of Cards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/draw-cards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deck_id": "new"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/draw-cards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deck_id": "new"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deck_id` | string | yes | Deck identifier returned by a create deck action, or new to create a shuffled deck and draw immediately. Default: `new`. |
| `count` | number | no | Number of cards to draw. Default: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cards": [
        {}
      ],
      "deck_id": "string",
      "remaining": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cards` | array<object> | Cards drawn from the deck. |
| `deck_id` | string | Identifier for the deck. |
| `remaining` | number | Cards remaining in the deck. |
| `success` | boolean | Whether the draw operation succeeded. |

## Native endpoint

Through the native Deck of Cards API, this operation is `GET deck/{{deck_id}}/draw/` (base URL `https://www.deckofcardsapi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/draw-cards.md) for the provider-specific parameters and requirements.

