# Supernotes: Get Comments

Retrieves comments for a Supernotes card.

```
POST https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supernotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-comments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-comments/run', {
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
| `cardId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cardId": "string",
      "createdWhen": "2026-05-07T12:00:00.000Z",
      "html": "string",
      "id": "string",
      "markup": "string",
      "modifiedWhen": "2026-05-07T12:00:00.000Z",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cardId` | string |  |
| `createdWhen` | date |  |
| `html` | string |  |
| `id` | string |  |
| `markup` | string |  |
| `modifiedWhen` | date |  |
| `userId` | string |  |

## Native endpoint

Through the native Supernotes API, this operation is `GET /comments/:card_id` (base URL `https://api.supernotes.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-comments.md) for the provider-specific parameters and requirements.

