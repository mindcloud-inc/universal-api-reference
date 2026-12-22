# Deck of Cards: Return Pile Cards to Deck

Returns pile cards to a deck in Deck of Cards.

```
POST https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/return-pile-cards-to-deck/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deck of Cards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/return-pile-cards-to-deck/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deck_id": "string",
    "pile_name": "discard"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deckOfCards/actions/return-pile-cards-to-deck/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deck_id": "string",
      "pile_name": "discard"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deck_id` | string | yes | Deck identifier returned by a create deck action. |
| `pile_name` | string | yes | Pile name whose cards should be returned to the main deck. Default: `discard`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cards` | string | no | Optional comma-separated card codes to return from the pile to the main deck. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deck_id": "string",
      "piles": {},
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
| `deck_id` | string | Identifier for the deck. |
| `piles` | object | Pile state keyed by pile name. |
| `remaining` | number | Cards remaining in the main deck. |
| `success` | boolean | Whether the pile return operation succeeded. |

## Native endpoint

Through the native Deck of Cards API, this operation is `GET deck/{{deck_id}}/pile/{{pile_name}}/return/` (base URL `https://www.deckofcardsapi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/return-pile-cards-to-deck.md) for the provider-specific parameters and requirements.

