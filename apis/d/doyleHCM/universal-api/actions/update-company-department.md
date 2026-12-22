# Doyle HCM: Update company department

Updates a company department in Doyle HCM.

```
POST https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/update-company-department/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doyle HCM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/update-company-department/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1,
    "departmentId": 1,
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/update-company-department/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1,
      "departmentId": 1,
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes |  |
| `departmentId` | number | yes |  |
| `name` | string | yes |  |
| `phone` | string | no |  |
| `ext` | string | no |  |
| `managerId` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Updated department identifier. |
| `name` | string | Updated department name. |
| `phone` | string | Updated department phone number when returned. |

## Native endpoint

Through the native Doyle HCM API, this operation is `PATCH /wep/companies/:companyId/departments/:departmentId` (base URL `https://api.worklio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company-department.md) for the provider-specific parameters and requirements.

