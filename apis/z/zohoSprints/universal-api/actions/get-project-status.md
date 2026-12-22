# Zoho Sprints: Get Project Status

Retrieves project item statuses from Zoho Sprints.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-project-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sprints `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-project-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "projectId": "string",
    "index": "1",
    "range": "10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-project-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "projectId": "string",
      "index": "1",
      "range": "10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes |  |
| `projectId` | string | yes |  |
| `index` | number | yes | Default: `1`. |
| `range` | number | yes | Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasCustomStatusAvailable": true,
      "hasPermission_customStatus": true,
      "isDefault": true,
      "status": "string",
      "status_prop": {},
      "statusIds": [
        "string"
      ],
      "statusJObj": {},
      "userDisplayName": {},
      "wipType": 1,
      "workflowId": "string",
      "workflowName": "Ava Chen",
      "zsuserIdvsZUID": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasCustomStatusAvailable` | boolean |  |
| `hasPermission_customStatus` | boolean |  |
| `isDefault` | boolean |  |
| `status` | string |  |
| `status_prop` | object |  |
| `statusIds` | array<string> |  |
| `statusJObj` | object |  |
| `userDisplayName` | object |  |
| `wipType` | number |  |
| `workflowId` | string |  |
| `workflowName` | string |  |
| `zsuserIdvsZUID` | object |  |

## Native endpoint

Through the native Zoho Sprints API, this operation is `GET /team/:teamId/projects/:projectId/itemstatus/` (base URL `https://sprintsapi.zoho.com/zsapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-status.md) for the provider-specific parameters and requirements.

