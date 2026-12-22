# Xata: Get branch details



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/describe-branch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/describe-branch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string",
    "projectID": "string",
    "branchID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/describe-branch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string",
      "projectID": "string",
      "branchID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationID` | string | yes | Unique identifier of the organization containing the project |
| `projectID` | string | yes | Unique identifier of the project containing the branch |
| `branchID` | string | yes | Unique identifier of the branch to retrieve details for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backupConfiguration": {},
      "backupsEnabled": true,
      "configuration": {},
      "connectionString": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "parentID": "string",
      "publicAccess": true,
      "region": "string",
      "scaleToZero": {},
      "status": {},
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backupConfiguration` | object |  |
| `backupsEnabled` | boolean | Whether the branch is in a region that supports backups |
| `configuration` | object |  |
| `connectionString` | string | Database connection string for accessing this branch |
| `createdAt` | date | Timestamp when the branch was created |
| `description` | string | Optional description of the branch purpose or contents |
| `id` | string | Unique identifier for the branch |
| `name` | string | Human-readable name of the branch |
| `parentID` | string | Identifier of the parent branch if this is a derived branch, null otherwise |
| `publicAccess` | boolean | Whether the branch allows public access without authentication |
| `region` | string | Geographic region where the branch is deployed |
| `scaleToZero` | object |  |
| `status` | object |  |
| `updatedAt` | date | Timestamp when the branch was last updated |

## Native endpoint

Through the native Xata API, this operation is `GET /organizations/:organizationID/projects/:projectID/branches/:branchID` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-branch.md) for the provider-specific parameters and requirements.

