# Habitica: Get Member Achievements

Retrieves a member's achievements from Habitica.

```
POST https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-member-achievements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Habitica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-member-achievements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "memberId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-member-achievements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "memberId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | string | yes | The Habitica member ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "challenges": [
        {}
      ],
      "perfect": 1,
      "quests": {},
      "streak": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `challenges` | array<object> |  |
| `perfect` | number |  |
| `quests` | object |  |
| `streak` | number |  |

## Native endpoint

Through the native Habitica API, this operation is `GET /members/:memberId/achievements` (base URL `https://habitica.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-achievements.md) for the provider-specific parameters and requirements.

