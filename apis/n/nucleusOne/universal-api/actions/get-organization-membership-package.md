# Nucleus One: Get Organization Membership Package

Retrieves organization membership details from Nucleus One.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-membership-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-membership-package/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-organization-membership-package/run', {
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
      "Expiration": "2026-05-07T12:00:00.000Z",
      "FreeUsers": 1,
      "IsAdmin": true,
      "IsExpired": true,
      "IsExpiringSoon": true,
      "Organization": {},
      "OrganizationMember": {},
      "UserID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$schema` | string |  |
| `Expiration` | date |  |
| `FreeUsers` | number |  |
| `IsAdmin` | boolean |  |
| `IsExpired` | boolean |  |
| `IsExpiringSoon` | boolean |  |
| `Organization` | object |  |
| `OrganizationMember` | object |  |
| `UserID` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizationMembershipPackages/:organizationId` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-membership-package.md) for the provider-specific parameters and requirements.

