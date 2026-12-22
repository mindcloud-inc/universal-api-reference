# Ninety.io: Get Rock by Id

Retrieves a rock from Ninety.io by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-rock-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninety.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-rock-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-rock-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "archivedDate": {},
      "companyId": "string",
      "completed": true,
      "completedDate": {},
      "createdByUserId": "string",
      "createdDate": "string",
      "deleted": true,
      "description": "string",
      "dueDate": "string",
      "dueDateQuarter": "string",
      "followers": [
        "string"
      ],
      "Id": "string",
      "levelCode": "string",
      "ordinal": 1,
      "originalDueDate": {},
      "planningBoardOrdinal": 1,
      "quarter": "string",
      "statusCode": "string",
      "teamId": "string",
      "title": "string",
      "updatedAt": {},
      "updatedBy": {},
      "userId": "string",
      "userOrdinal": 1,
      "V": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `archivedDate` | object |  |
| `companyId` | string |  |
| `completed` | boolean |  |
| `completedDate` | object |  |
| `createdByUserId` | string |  |
| `createdDate` | string |  |
| `deleted` | boolean |  |
| `description` | string |  |
| `dueDate` | string |  |
| `dueDateQuarter` | string |  |
| `followers[]` | string |  |
| `Id` | string |  |
| `levelCode` | string |  |
| `ordinal` | number |  |
| `originalDueDate` | object |  |
| `planningBoardOrdinal` | number |  |
| `quarter` | string |  |
| `statusCode` | string |  |
| `teamId` | string |  |
| `title` | string |  |
| `updatedAt` | object |  |
| `updatedBy` | object |  |
| `userId` | string |  |
| `userOrdinal` | number |  |
| `V` | number |  |

## Native endpoint

Through the native Ninety.io API, this operation is `GET /v1/rocks/:id` (base URL `https://api.public.ninety.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rock-by-id.md) for the provider-specific parameters and requirements.

