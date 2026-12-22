# SpreadsheetWeb Hub: List Tags

Retrieves tags from a SpreadsheetWeb Hub workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SpreadsheetWeb Hub `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/list-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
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
| `workspaceId` | string | yes | SpreadsheetWeb workspace UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "icon": 1,
      "isOutline": true,
      "isRounded": true,
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "style": 1,
      "tagId": "string",
      "tagRelationships": [
        [
          {}
        ]
      ],
      "text": "string",
      "textColor": "string",
      "type": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `creationDate` | date |  |
| `icon` | number |  |
| `isOutline` | boolean |  |
| `isRounded` | boolean |  |
| `modificationDate` | date |  |
| `style` | number |  |
| `tagId` | string |  |
| `tagRelationships[]` | array<object> |  |
| `tagRelationships[].applicationId` | string |  |
| `tagRelationships[].dashboardId` | string |  |
| `tagRelationships[].relationshipType` | number |  |
| `tagRelationships[].tagId` | string |  |
| `tagRelationships[].tagRelationshipId` | string |  |
| `tagRelationships[].userId` | string |  |
| `tagRelationships[].workspaceId` | string |  |
| `text` | string |  |
| `textColor` | string |  |
| `type` | number |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native SpreadsheetWeb Hub API, this operation is `POST /tags/list/:workspaceId` (base URL `https://api.spreadsheetweb.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

