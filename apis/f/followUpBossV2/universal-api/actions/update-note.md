# Follow Up Boss: Update Note

Updates an existing note in Follow Up Boss.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The note ID. |
| `body` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionPlanId": 1,
      "automationId": 1,
      "body": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "createdById": 1,
      "id": 1,
      "isExternal": true,
      "isHtml": true,
      "personId": 1,
      "showContent": true,
      "subject": "string",
      "systemId": 1,
      "systemName": "Ava Chen",
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "updatedById": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionPlanId` | number |  |
| `automationId` | number |  |
| `body` | string |  |
| `created` | date |  |
| `createdBy` | string |  |
| `createdById` | number |  |
| `id` | number |  |
| `isExternal` | boolean |  |
| `isHtml` | boolean |  |
| `personId` | number |  |
| `showContent` | boolean |  |
| `subject` | string |  |
| `systemId` | number |  |
| `systemName` | string |  |
| `type` | string |  |
| `updated` | date |  |
| `updatedBy` | string |  |
| `updatedById` | number |  |

## Native endpoint

Through the native Follow Up Boss API, this operation is `PUT notes/:id` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-note.md) for the provider-specific parameters and requirements.

