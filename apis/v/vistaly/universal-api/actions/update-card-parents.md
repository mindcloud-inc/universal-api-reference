# Vistaly: Update Card Parents

Updates a card's parents in Vistaly.

```
POST https://connect.mindcloud.co/v2/universal/apps/vistaly/actions/update-card-parents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vistaly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vistaly/actions/update-card-parents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vistaly/actions/update-card-parents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cardId` | string | yes | The unique identifier for the card. |
| `add[]` | array<object> | no | Parents to add to the card. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `remove[]` | array<object> | no | Parents to remove from the card. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vistaly API returns.

## Native endpoint

Through the native Vistaly API, this operation is `PUT /beta/cards/{cardId}/parents` (base URL `https://api.vistaly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-card-parents.md) for the provider-specific parameters and requirements.

