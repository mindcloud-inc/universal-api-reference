# EARLY: Create Leave for User

Creates a leave in EARLY for a user.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-leave-for-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-leave-for-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "236282",
    "typeId": "1",
    "startDate": "2026-04-11T09:00:00.000",
    "endDate": "2026-04-11T17:00:00.000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-leave-for-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "236282",
      "typeId": "1",
      "startDate": "2026-04-11T09:00:00.000",
      "endDate": "2026-04-11T17:00:00.000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | User ID. Default: `236282`. |
| `typeId` | string | yes | Leave type ID. Default: `1`. |
| `startDate` | string | yes | Leave start timestamp. Default: `2026-04-11T09:00:00.000`. |
| `endDate` | string | yes | Leave end timestamp. Default: `2026-04-11T17:00:00.000`. |
| `note` | string | no | Optional leave note. Default: `MindCloud default leave-for-user test`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `POST /api/v4/users/:userId/leaves` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-leave-for-user.md) for the provider-specific parameters and requirements.

