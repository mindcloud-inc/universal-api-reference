# OfficeMaps: Get Department Details

Retrieves department details from OfficeMaps.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeMaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-department-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `departmentId` | string | yes | The OfficeMaps department UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "departmentAdministrators": [
        "string"
      ],
      "departmentId": "string",
      "departmentManagers": [
        "string"
      ],
      "departmentMembers": [
        "string"
      ],
      "description": "string",
      "isHidden": true,
      "isVisible": true,
      "name": "Ava Chen",
      "parentDepartmentId": "string",
      "searchTags": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departmentAdministrators` | array<string> | Administrator person IDs. |
| `departmentId` | string | Department UUID. |
| `departmentManagers` | array<string> | Manager person IDs. |
| `departmentMembers` | array<string> | Member person IDs. |
| `description` | string | Department description. |
| `isHidden` | boolean | Whether the department is hidden. |
| `isVisible` | boolean | Whether the department is visible. |
| `name` | string | Department name. |
| `parentDepartmentId` | string | Parent department UUID when present. |
| `searchTags` | string | Search tags. |

## Native endpoint

Through the native OfficeMaps API, this operation is `GET /v1/department/:departmentId` (base URL `https://api.officemaps.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-department-details.md) for the provider-specific parameters and requirements.

