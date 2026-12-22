# SweetProcess: Get Procedure

Retrieves a procedure from SweetProcess.

```
POST https://connect.mindcloud.co/v2/universal/apps/sweetProcess/actions/get-procedure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SweetProcess `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sweetProcess/actions/get-procedure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sweetProcess/actions/get-procedure/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The numeric SweetProcess procedure ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "approvedAt": "2026-05-07T12:00:00.000Z",
      "approvedBy": {},
      "author": {},
      "canAssign": true,
      "canChange": true,
      "canDelete": true,
      "canEdit": true,
      "canExport": true,
      "connections": [
        {}
      ],
      "content": "string",
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currentVersion": {},
      "description": {},
      "diagramPngStatus": "string",
      "diagramPngUrl": "https://example.com",
      "editedAt": "2026-05-07T12:00:00.000Z",
      "embedUrl": "https://example.com",
      "hashid": "string",
      "htmlUrl": "https://example.com",
      "id": 1,
      "isLarge": true,
      "lanes": {},
      "lastReviewAt": "2026-05-07T12:00:00.000Z",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nextReviewAt": "2026-05-07T12:00:00.000Z",
      "originalAuthor": {},
      "policies": [
        {}
      ],
      "private": true,
      "processes": [
        {}
      ],
      "reviewer": {},
      "reviewPeriodMonths": 1,
      "signoffRequestedAt": "2026-05-07T12:00:00.000Z",
      "signoffRequestedBy": {},
      "slug": "string",
      "stepsBlockedAt": "2026-05-07T12:00:00.000Z",
      "tags": [
        "string"
      ],
      "teamMemberships": [
        {}
      ],
      "teamNames": [
        "Ava Chen"
      ],
      "templateAt": "2026-05-07T12:00:00.000Z",
      "thumbnail": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `approvedAt` | date |  |
| `approvedBy` | object |  |
| `author` | object |  |
| `canAssign` | boolean |  |
| `canChange` | boolean |  |
| `canDelete` | boolean |  |
| `canEdit` | boolean |  |
| `canExport` | boolean |  |
| `connections` | array<object> |  |
| `content` | string |  |
| `contentType` | string |  |
| `createdAt` | date |  |
| `currentVersion` | object |  |
| `description` | object |  |
| `diagramPngStatus` | string |  |
| `diagramPngUrl` | string |  |
| `editedAt` | date |  |
| `embedUrl` | string |  |
| `hashid` | string |  |
| `htmlUrl` | string |  |
| `id` | number |  |
| `isLarge` | boolean |  |
| `lanes` | object |  |
| `lastReviewAt` | date |  |
| `modifiedAt` | date |  |
| `name` | string |  |
| `nextReviewAt` | date |  |
| `originalAuthor` | object |  |
| `policies` | array<object> |  |
| `private` | boolean |  |
| `processes` | array<object> |  |
| `reviewer` | object |  |
| `reviewPeriodMonths` | number |  |
| `signoffRequestedAt` | date |  |
| `signoffRequestedBy` | object |  |
| `slug` | string |  |
| `stepsBlockedAt` | date |  |
| `tags` | array<string> |  |
| `teamMemberships` | array<object> |  |
| `teamNames` | array<string> |  |
| `templateAt` | date |  |
| `thumbnail` | string |  |
| `url` | string |  |

## Native endpoint

Through the native SweetProcess API, this operation is `GET /procedures/:id/` (base URL `https://www.sweetprocess.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-procedure.md) for the provider-specific parameters and requirements.

