# Nucleus One: Get Organization Permissions

Retrieves organization permissions from Nucleus One.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "Enter organizationId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "Enter organizationId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization Example: `Enter organizationId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$schema": "string",
      "Disabled": true,
      "IsAdmin": true,
      "IsReadOnly": true,
      "OrganizationID": "string",
      "OrganizationMemberID": "string",
      "OrganizationName": "Ava Chen",
      "UserEmail": "ava@example.com",
      "UserID": "string",
      "UserName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$schema` | string |  |
| `Disabled` | boolean |  |
| `IsAdmin` | boolean |  |
| `IsReadOnly` | boolean |  |
| `OrganizationID` | string |  |
| `OrganizationMemberID` | string |  |
| `OrganizationName` | string |  |
| `UserEmail` | string |  |
| `UserID` | string |  |
| `UserName` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizations/:organizationId/permissions` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-permissions.md) for the provider-specific parameters and requirements.

