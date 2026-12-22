# Less Annoying CRM: List Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Less Annoying CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/list-notes/run', {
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
| `sortDirection` | string | no | Ascending or Descending note order by date. |
| `dateFilterStart` | date | no | Only return notes on or after this date/time. |
| `dateFilterEnd` | date | no | Only return notes on or before this date/time. |
| `userFilter` | string | no | JSON array of UserIds to filter by author. |
| `contactId` | string | no | Only return notes attached to this contact. |
| `maxNumberOfResults` | number | no | Maximum number of results to return. |
| `page` | number | no | Pagination page number starting at 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactId": "string",
      "contactMetaData": {
        "assignedTo": "string",
        "name": "Ava Chen"
      },
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateDisplayedInHistory": "2026-05-07T12:00:00.000Z",
      "isRichText": true,
      "note": "string",
      "noteId": "string",
      "pipelineInfo": {
        "pipelineId": "string",
        "pipelineItemId": "string",
        "pipelineMetaData": {
          "name": "Ava Chen"
        },
        "previousStatusId": "string",
        "statusId": "string",
        "statusMetaData": {
          "name": "Ava Chen"
        }
      },
      "userId": "string",
      "userMetaData": {
        "firstName": "Ava",
        "lastName": "Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactId` | string |  |
| `contactMetaData.assignedTo` | string |  |
| `contactMetaData.name` | string |  |
| `dateCreated` | date |  |
| `dateDisplayedInHistory` | date |  |
| `isRichText` | boolean |  |
| `note` | string |  |
| `noteId` | string |  |
| `pipelineInfo.pipelineId` | string |  |
| `pipelineInfo.pipelineItemId` | string |  |
| `pipelineInfo.pipelineMetaData.name` | string |  |
| `pipelineInfo.previousStatusId` | string |  |
| `pipelineInfo.statusId` | string |  |
| `pipelineInfo.statusMetaData.name` | string |  |
| `userId` | string |  |
| `userMetaData.firstName` | string |  |
| `userMetaData.lastName` | string |  |

## Native endpoint

Through the native Less Annoying CRM API, this operation is `POST /` (base URL `https://api.lessannoyingcrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

