# Eventee: List Groups

Retrieves groups from Eventee.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "agenda": true,
      "color": "string",
      "emoji": "string",
      "gamification": true,
      "id": 1,
      "isDefault": true,
      "name": "Ava Chen",
      "networking": true,
      "newsfeed": true,
      "publicName": "Ava Chen",
      "sessionRatings": true,
      "socialWall": true,
      "ticketNames": [
        "Ava Chen"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agenda` | boolean | Whether agenda is enabled for the group. |
| `color` | string | Group color value. |
| `emoji` | string | Group emoji. |
| `gamification` | boolean | Whether gamification is enabled for the group. |
| `id` | number | Group ID. |
| `isDefault` | boolean | Whether the group is the default group. |
| `name` | string | Internal group name. |
| `networking` | boolean | Whether networking is enabled for the group. |
| `newsfeed` | boolean | Whether newsfeed is enabled for the group. |
| `publicName` | string | Public group name. |
| `sessionRatings` | boolean | Whether session ratings are enabled for the group. |
| `socialWall` | boolean | Whether the social wall is enabled for the group. |
| `ticketNames` | array<string> | Ticket name list. |

## Native endpoint

Through the native Eventee API, this operation is `GET /groups` (base URL `https://api.eventee.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

