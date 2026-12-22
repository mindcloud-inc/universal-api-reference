# Recombee: Recommend Items to User

Retrieves item recommendations for a user from Recombee.

```
POST https://connect.mindcloud.co/v2/universal/apps/recombee/actions/recommend-items-to-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recombee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recombee/actions/recommend-items-to-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "user-123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recombee/actions/recommend-items-to-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "user-123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | string | no |  |
| `userId` | string | yes | Example: `user-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "numberNextRecommsCalls": 1,
      "recommId": "string",
      "recomms": [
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
| `numberNextRecommsCalls` | number | Number of follow-up recommendation calls suggested by Recombee. |
| `recommId` | string | Recommendation request identifier returned by Recombee. |
| `recomms` | array<object> | Recommended items returned by Recombee, each with an item id. |

## Native endpoint

Through the native Recombee API, this operation is `POST /recomms/users/:userId/items/` (base URL `https://rapi.recombee.com/{{credentials.databaseId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/recommend-items-to-user.md) for the provider-specific parameters and requirements.

