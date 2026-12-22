# Teamdeck: List Vacations

Retrieves vacations from your Teamdeck organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamdeck/actions/list-vacations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamdeck `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamdeck/actions/list-vacations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamdeck/actions/list-vacations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no |  |
| `expand` | string | no |  |
| `resourceIds` | string | no |  |
| `externalIds` | string | no |  |
| `startDateFrom` | string | no |  |
| `startDateTo` | string | no |  |
| `endDateFrom` | string | no |  |
| `endDateTo` | string | no |  |
| `date` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approverResourceId": 1,
      "creatorResourceId": 1,
      "description": "string",
      "editorResourceId": 1,
      "endDate": "string",
      "externalId": "string",
      "id": 1,
      "periodId": 1,
      "reasonId": 1,
      "requestedApproverId": 1,
      "requestedApproverResourceId": 1,
      "resourceId": 1,
      "startDate": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approverResourceId` | number |  |
| `creatorResourceId` | number |  |
| `description` | string |  |
| `editorResourceId` | number |  |
| `endDate` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `periodId` | number |  |
| `reasonId` | number |  |
| `requestedApproverId` | number |  |
| `requestedApproverResourceId` | number |  |
| `resourceId` | number |  |
| `startDate` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Teamdeck API, this operation is `GET /vacations` (base URL `https://api.teamdeck.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vacations.md) for the provider-specific parameters and requirements.

