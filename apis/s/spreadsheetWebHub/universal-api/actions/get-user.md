# SpreadsheetWeb Hub: Get User

Retrieves a user from SpreadsheetWeb Hub.

```
POST https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SpreadsheetWeb Hub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | SpreadsheetWeb workspace UUID. |
| `userId` | string | yes | SpreadsheetWeb user UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "defaultDashboardId": "string",
      "isOwner": true,
      "isSupportAccess": true,
      "lastAppliedTemplateId": "string",
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date |  |
| `defaultDashboardId` | string |  |
| `isOwner` | boolean |  |
| `isSupportAccess` | boolean |  |
| `lastAppliedTemplateId` | string |  |
| `modificationDate` | date |  |
| `userId` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native SpreadsheetWeb Hub API, this operation is `GET /users/get/:workspaceId/:userId` (base URL `https://api.spreadsheetweb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

