# TalentLMS: List Courses

Retrieves courses from a TalentLMS domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-courses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-courses/run', {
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
| `pageNumber` | number | no | Page number for paginated results. |
| `pageSize` | number | no | Number of records per page (max 100). Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capacity": 1,
      "category": {},
      "code": "string",
      "creationDate": "string",
      "description": {},
      "id": 1,
      "isHiddenFromCatalog": true,
      "isLocked": true,
      "isPrerequisite": true,
      "lastUpdatedOn": "string",
      "level": 1,
      "name": "Ava Chen",
      "price": {},
      "publicKey": "string",
      "remainingLicenses": 1,
      "status": "string",
      "timeLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capacity` | number |  |
| `category` | object |  |
| `code` | string |  |
| `creationDate` | string |  |
| `description` | object |  |
| `id` | number |  |
| `isHiddenFromCatalog` | boolean |  |
| `isLocked` | boolean |  |
| `isPrerequisite` | boolean |  |
| `lastUpdatedOn` | string |  |
| `level` | number |  |
| `name` | string |  |
| `price` | object |  |
| `publicKey` | string |  |
| `remainingLicenses` | number |  |
| `status` | string |  |
| `timeLimit` | number |  |

## Native endpoint

Through the native TalentLMS API, this operation is `GET /courses` (base URL `https://{{credentials.domain}}.talentlms.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-courses.md) for the provider-specific parameters and requirements.

