# Zoho CRM: Update Lead

Updates an existing lead in Zoho CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/update-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/update-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {}
    ],
    "data[].id": "7323083000000740001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/update-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data[]": [{}],
      "data[].id": "7323083000000740001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[]` | array<object> | yes | Lead records to update. |
| `data[].id` | string | yes | Example: `7323083000000740001`. |
| `data[].company` | string | no | Example: `MindCloud Wizard Updated`. |
| `data[].lastName` | string | no | Example: `Wizard Lead 20260311 1`. |
| `data[].firstName` | string | no | Example: `Codex`. |
| `data[].email` | string | no | Example: `wizard.lead.20260311.1@example.com`. |
| `data[].leadSource` | string | no | Example: `Employee Referral`. |
| `data[].state` | string | no | Example: `Texas`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "details": {
        "createdBy": {
          "id": "string",
          "name": "Ava Chen"
        },
        "createdTime": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "modifiedBy": {
          "id": "string",
          "name": "Ava Chen"
        },
        "modifiedTime": "2026-05-07T12:00:00.000Z"
      },
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `details.createdBy.id` | string |  |
| `details.createdBy.name` | string |  |
| `details.createdTime` | date |  |
| `details.id` | string |  |
| `details.modifiedBy.id` | string |  |
| `details.modifiedBy.name` | string |  |
| `details.modifiedTime` | date |  |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Zoho CRM API, this operation is `PUT /Leads` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead.md) for the provider-specific parameters and requirements.

