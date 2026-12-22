# 4HSE: List Equipment

Retrieves equipment from 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-equipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-equipment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-equipment/run', {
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
| `filter.projectId` | string | no | Filter by project ID. |
| `filter.name` | string | no | Filter by name. |
| `history` | boolean | no | Include historicized equipment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "code": "string",
      "description": "string",
      "equipmentId": "string",
      "model": "string",
      "name": "Ava Chen",
      "officeEquipmentId": "string",
      "officeId": "string",
      "officeName": "Ava Chen",
      "ownedActive": true,
      "parentActive": true,
      "permission": "string",
      "projectId": "string",
      "projectName": "Ava Chen",
      "projectType": "string",
      "serial": "string",
      "vendor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `code` | string |  |
| `description` | string |  |
| `equipmentId` | string |  |
| `model` | string |  |
| `name` | string |  |
| `officeEquipmentId` | string |  |
| `officeId` | string |  |
| `officeName` | string |  |
| `ownedActive` | boolean |  |
| `parentActive` | boolean |  |
| `permission` | string |  |
| `projectId` | string |  |
| `projectName` | string |  |
| `projectType` | string |  |
| `serial` | string |  |
| `vendor` | string |  |

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/equipment/index` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-equipment.md) for the provider-specific parameters and requirements.

