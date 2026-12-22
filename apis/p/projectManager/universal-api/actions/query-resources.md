# ProjectManager: Query Resources

Finds resources in ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-resources/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `top` | number | no | The number of records to return Example: `25`. |
| `skip` | number | no | Skips the given number of records and then returns $top records Example: `0`. |
| `filter` | string | no | Filter the expression according to oData queries Example: `name ne ''`. |
| `orderby` | string | no | Order collection by this field. Example: `createDate desc`. |
| `expand` | string | no | Include related data in the response Example: `tasks`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approver": {
        "id": "string",
        "name": "Ava Chen"
      },
      "avatarUrl": "https://example.com",
      "city": "string",
      "color": "string",
      "colorName": "Ava Chen",
      "country": "string",
      "countryName": "Ava Chen",
      "createdBy": "string",
      "createdDate": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "hourlyRate": 1,
      "id": "string",
      "initials": "string",
      "isActive": true,
      "language": "string",
      "lastName": "Chen",
      "modifiedBy": "string",
      "modifiedDate": "string",
      "name": "Ava Chen",
      "notes": "string",
      "onlineDateTime": "string",
      "phone": "string",
      "resourceTypeId": 1,
      "role": "string",
      "skills": {
        "id": "string",
        "inUse": true,
        "name": "Ava Chen"
      },
      "state": "string",
      "teams": {
        "id": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approver.id` | string |  |
| `approver.name` | string |  |
| `avatarUrl` | string |  |
| `city` | string |  |
| `color` | string |  |
| `colorName` | string |  |
| `country` | string |  |
| `countryName` | string |  |
| `createdBy` | string |  |
| `createdDate` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `hourlyRate` | number |  |
| `id` | string |  |
| `initials` | string |  |
| `isActive` | boolean |  |
| `language` | string |  |
| `lastName` | string |  |
| `modifiedBy` | string |  |
| `modifiedDate` | string |  |
| `name` | string |  |
| `notes` | string |  |
| `onlineDateTime` | string |  |
| `phone` | string |  |
| `resourceTypeId` | number |  |
| `role` | string |  |
| `skills.id` | string |  |
| `skills.inUse` | boolean |  |
| `skills.name` | string |  |
| `state` | string |  |
| `teams.id` | string |  |
| `teams.name` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/resources` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-resources.md) for the provider-specific parameters and requirements.

