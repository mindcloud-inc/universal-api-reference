# Toggl Track: List Projects

Retrieves projects from a Toggl Track workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<number> | yes |  |
| `active` | boolean | no |  |
| `since` | number | no |  |
| `billable` | boolean | no |  |
| `name` | string | no |  |
| `search` | string | no |  |
| `page` | number | no |  |
| `perPage` | number | no |  |
| `sortField` | string | no |  |
| `sortOrder` | string | no |  |
| `onlyTemplates` | boolean | no |  |
| `onlyMe` | boolean | no |  |
| `onlyEditable` | boolean | no |  |
| `sortPinned` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "actualHours": {},
      "actualSeconds": {},
      "at": "string",
      "autoEstimates": true,
      "billable": true,
      "canTrackTime": true,
      "cid": {},
      "clientId": {},
      "clientName": {},
      "color": "string",
      "createdAt": "string",
      "currency": {},
      "estimatedHours": {},
      "estimatedSeconds": {},
      "fixedFee": {},
      "id": 1,
      "isPrivate": true,
      "name": "Ava Chen",
      "pinned": true,
      "rate": {},
      "rateLastUpdated": {},
      "recurring": true,
      "recurringParameters": {},
      "serverDeletedAt": {},
      "startDate": "string",
      "status": "string",
      "template": true,
      "templateId": {},
      "totalCount": 1,
      "wid": 1,
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `actualHours` | object |  |
| `actualSeconds` | object |  |
| `at` | string |  |
| `autoEstimates` | boolean |  |
| `billable` | boolean |  |
| `canTrackTime` | boolean |  |
| `cid` | object |  |
| `clientId` | object |  |
| `clientName` | object |  |
| `color` | string |  |
| `createdAt` | string |  |
| `currency` | object |  |
| `estimatedHours` | object |  |
| `estimatedSeconds` | object |  |
| `fixedFee` | object |  |
| `id` | number |  |
| `isPrivate` | boolean |  |
| `name` | string |  |
| `pinned` | boolean |  |
| `rate` | object |  |
| `rateLastUpdated` | object |  |
| `recurring` | boolean |  |
| `recurringParameters` | object |  |
| `serverDeletedAt` | object |  |
| `startDate` | string |  |
| `status` | string |  |
| `template` | boolean |  |
| `templateId` | object |  |
| `totalCount` | number |  |
| `wid` | number |  |
| `workspaceId` | number |  |

## Native endpoint

Through the native Toggl Track API, this operation is `GET /api/v9/workspaces/:workspace_id/projects` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

