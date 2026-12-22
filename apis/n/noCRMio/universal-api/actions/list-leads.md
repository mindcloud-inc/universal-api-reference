# noCRM.io: List Leads

Retrieves leads from noCRM.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a noCRM.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-leads/run', {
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
| `dateRangeType` | string | no | Which lead date to use for the date range. |
| `email` | string | no | Filter leads that contain an email address. |
| `endDate` | string | no | End of the date range filter. |
| `fieldKey` | string | no | Custom-field key used together with Field Value. |
| `fieldValue` | string | no | Value for the selected custom-field key. |
| `includeUnassigned` | string | no | Include unassigned leads in the results. |
| `starred` | string | no | Return only starred leads when true. |
| `startDate` | string | no | Start of the date range filter. |
| `status` | string | no | Filter leads by one or more statuses. |
| `step` | string | no | Filter leads by step names or step IDs. |
| `tags` | string | no | Return leads that contain all specified tags. |
| `updatedAfter` | string | no | Return leads updated after this date. |
| `userId` | string | no | Filter leads assigned to a specific user ID or email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "clientFolderId": 1,
      "clientFolderName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "pipeline": "string",
      "probability": 1,
      "starred": true,
      "status": "string",
      "step": "string",
      "stepId": 1,
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `clientFolderId` | number |  |
| `clientFolderName` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | number |  |
| `pipeline` | string |  |
| `probability` | number |  |
| `starred` | boolean |  |
| `status` | string |  |
| `step` | string |  |
| `stepId` | number |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native noCRM.io API, this operation is `GET /leads` (base URL `{{credentials.baseUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

