# TalentHR: List Time Off Types

Retrieves time off types from TalentHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-time-off-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-time-off-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-time-off-types/run', {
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
      "allowExceeding": true,
      "budget": "string",
      "calendarBlocking": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isDefault": true,
      "isDisabled": true,
      "name": "Ava Chen",
      "needsApproval": true,
      "paid": true,
      "period": "string",
      "slug": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "visibleInternally": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowExceeding` | boolean |  |
| `budget` | string |  |
| `calendarBlocking` | boolean |  |
| `createdAt` | date |  |
| `deletedAt` | date |  |
| `id` | number |  |
| `isDefault` | boolean |  |
| `isDisabled` | boolean |  |
| `name` | string |  |
| `needsApproval` | boolean |  |
| `paid` | boolean |  |
| `period` | string |  |
| `slug` | string |  |
| `updatedAt` | date |  |
| `visibleInternally` | boolean |  |

## Native endpoint

Through the native TalentHR API, this operation is `GET /time-off-types` (base URL `https://pubapi.talenthr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-off-types.md) for the provider-specific parameters and requirements.

