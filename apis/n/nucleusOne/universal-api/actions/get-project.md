# Nucleus One: Get Project

Retrieves a project from Nucleus One.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "Enter organizationId",
    "projectId": "Enter projectId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "Enter organizationId",
      "projectId": "Enter projectId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Organization ID Example: `Enter organizationId`. |
| `projectId` | string | yes | Project ID Example: `Enter projectId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$schema": "string",
      "Access": {},
      "AccessModifiedOn": "2026-05-07T12:00:00.000Z",
      "AccessType": "string",
      "AccessTypeModifiedOn": "2026-05-07T12:00:00.000Z",
      "CreatedByUserEmail": "ava@example.com",
      "CreatedByUserID": "string",
      "CreatedByUserName": "Ava Chen",
      "CreatedOn": "2026-05-07T12:00:00.000Z",
      "Disabled": true,
      "ID": "string",
      "IsMarkedForPurge": true,
      "Name": "Ava Chen",
      "NameLower": "Ava Chen",
      "OrganizationID": "string",
      "PurgeMarkedByUserEmail": "ava@example.com",
      "PurgeMarkedByUserID": "string",
      "PurgeMarkedByUserName": "Ava Chen",
      "PurgeMarkedOn": "2026-05-07T12:00:00.000Z",
      "SourceContentCopy": true,
      "SourceID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$schema` | string |  |
| `Access` | object |  |
| `AccessModifiedOn` | date |  |
| `AccessType` | string |  |
| `AccessTypeModifiedOn` | date |  |
| `CreatedByUserEmail` | string |  |
| `CreatedByUserID` | string |  |
| `CreatedByUserName` | string |  |
| `CreatedOn` | date |  |
| `Disabled` | boolean |  |
| `ID` | string |  |
| `IsMarkedForPurge` | boolean |  |
| `Name` | string |  |
| `NameLower` | string |  |
| `OrganizationID` | string |  |
| `PurgeMarkedByUserEmail` | string |  |
| `PurgeMarkedByUserID` | string |  |
| `PurgeMarkedByUserName` | string |  |
| `PurgeMarkedOn` | date |  |
| `SourceContentCopy` | boolean |  |
| `SourceID` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizations/:organizationId/projects/:projectId` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

