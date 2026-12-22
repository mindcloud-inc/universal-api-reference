# 4HSE: List Work Groups

Retrieves work groups from 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-work-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-work-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-work-groups/run', {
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
| `filter` | object | no | Search filters. |
| `filter.officeId` | string | no | Filter by office ID. |
| `filter.workGroupType` | string | no | Filter by work group type. |
| `filter.name` | string | no | Filter by name. |
| `filter.projectId` | string | no | Filter by project ID. |
| `history` | boolean | no | Include historicized work groups. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "description": "string",
      "name": "Ava Chen",
      "officeId": "string",
      "officeName": "Ava Chen",
      "ownedActive": true,
      "parentActive": true,
      "permission": "string",
      "projectId": "string",
      "projectName": "Ava Chen",
      "projectType": "string",
      "workGroupId": "string",
      "workGroupType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `description` | string |  |
| `name` | string |  |
| `officeId` | string |  |
| `officeName` | string |  |
| `ownedActive` | boolean |  |
| `parentActive` | boolean |  |
| `permission` | string |  |
| `projectId` | string |  |
| `projectName` | string |  |
| `projectType` | string |  |
| `workGroupId` | string |  |
| `workGroupType` | string |  |

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/work-group/index` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-work-groups.md) for the provider-specific parameters and requirements.

