# Bonusly: List User Bonuses

Retrieves bonuses for a Bonusly user.

```
POST https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-user-bonuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bonusly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-user-bonuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-user-bonuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Bonusly user ID whose bonuses to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "amountWithCurrency": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "hashtag": "string",
      "id": "string",
      "reason": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `amountWithCurrency` | string |  |
| `createdAt` | date |  |
| `hashtag` | string |  |
| `id` | string |  |
| `reason` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Bonusly API, this operation is `GET /users/:id/bonuses` (base URL `https://bonus.ly/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-bonuses.md) for the provider-specific parameters and requirements.

