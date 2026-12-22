# Sifter: List Issues

Retrieves issues for a project from Sifter.

```
POST https://connect.mindcloud.co/v2/universal/apps/sifter/actions/list-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sifter `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sifter/actions/list-issues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sifter/actions/list-issues/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    },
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
| `assigneeIds` | string | no |  |
| `categoryIds` | string | no |  |
| `milestoneIds` | string | no |  |
| `priorityIds` | string | no | One or more priority IDs separated by hyphens, for example 1-2. |
| `projectId` | number | yes | The Sifter project ID. |
| `searchQuery` | string | no | Search issue text. |
| `statusIds` | string | no | One or more status IDs separated by hyphens, for example 209607-209608. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiUrl": "https://example.com",
      "assigneeEmail": "ava@example.com",
      "assigneeName": "Ava Chen",
      "attachmentCount": 1,
      "categoryName": "Ava Chen",
      "commentCount": 1,
      "createdAt": "string",
      "description": "string",
      "milestoneName": "Ava Chen",
      "number": 1,
      "openerEmail": "ava@example.com",
      "openerName": "Ava Chen",
      "priority": "string",
      "status": "string",
      "subject": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | string |  |
| `assigneeEmail` | string |  |
| `assigneeName` | string |  |
| `attachmentCount` | number |  |
| `categoryName` | string |  |
| `commentCount` | number |  |
| `createdAt` | string |  |
| `description` | string |  |
| `milestoneName` | string |  |
| `number` | number |  |
| `openerEmail` | string |  |
| `openerName` | string |  |
| `priority` | string |  |
| `status` | string |  |
| `subject` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Sifter API, this operation is `GET /projects/:project_id/issues` (base URL `https://{{credentials.subdomain}}.sifterapp.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-issues.md) for the provider-specific parameters and requirements.

