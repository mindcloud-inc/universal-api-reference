# Awork: List Users

Retrieves users from Awork.

```
POST https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Awork `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `showArchived` | boolean | no | Whether to include archived users. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "firstName": "Ava",
      "hasImage": true,
      "id": "string",
      "isArchived": true,
      "isDeactivated": true,
      "isExternal": true,
      "language": "string",
      "lastName": "Chen",
      "resourceVersion": 1,
      "shouldMigrateToConnect": true,
      "status": {
        "invitationAccepted": true,
        "isDeactivated": true
      },
      "updatedBy": "string",
      "updatedOn": "2026-05-07T12:00:00.000Z",
      "userContactInfos": [
        {
          "createdBy": "string",
          "createdOn": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "isAddress": true,
          "subType": "string",
          "type": "string",
          "updatedBy": "string",
          "updatedOn": "2026-05-07T12:00:00.000Z",
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string |  |
| `createdOn` | date |  |
| `firstName` | string |  |
| `hasImage` | boolean |  |
| `id` | string |  |
| `isArchived` | boolean |  |
| `isDeactivated` | boolean |  |
| `isExternal` | boolean |  |
| `language` | string |  |
| `lastName` | string |  |
| `resourceVersion` | number |  |
| `shouldMigrateToConnect` | boolean |  |
| `status.invitationAccepted` | boolean |  |
| `status.isDeactivated` | boolean |  |
| `updatedBy` | string |  |
| `updatedOn` | date |  |
| `userContactInfos[].createdBy` | string |  |
| `userContactInfos[].createdOn` | date |  |
| `userContactInfos[].id` | string |  |
| `userContactInfos[].isAddress` | boolean |  |
| `userContactInfos[].subType` | string |  |
| `userContactInfos[].type` | string |  |
| `userContactInfos[].updatedBy` | string |  |
| `userContactInfos[].updatedOn` | date |  |
| `userContactInfos[].value` | string |  |

## Native endpoint

Through the native Awork API, this operation is `GET /users` (base URL `https://api.awork.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

