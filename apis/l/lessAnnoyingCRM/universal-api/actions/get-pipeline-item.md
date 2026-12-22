# Less Annoying CRM: Get Pipeline Item



```
POST https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-pipeline-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Less Annoying CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-pipeline-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipelineItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-pipeline-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipelineItemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pipelineItemId` | string | yes | The pipeline item Id to fetch. |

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
      "createdBy": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "lastNote": "string",
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "lastUpdatedBy": "string",
      "numberOfUpdates": 1,
      "pipelineId": "string",
      "pipelineItemId": "string",
      "pipelineMetaData": {
        "name": "Ava Chen"
      },
      "statusId": "string",
      "statusMetaData": {
        "name": "Ava Chen"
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
| `createdBy` | string |  |
| `dateCreated` | date |  |
| `lastNote` | string |  |
| `lastUpdate` | date |  |
| `lastUpdatedBy` | string |  |
| `numberOfUpdates` | number |  |
| `pipelineId` | string |  |
| `pipelineItemId` | string |  |
| `pipelineMetaData.name` | string |  |
| `statusId` | string |  |
| `statusMetaData.name` | string |  |

## Native endpoint

Through the native Less Annoying CRM API, this operation is `POST /` (base URL `https://api.lessannoyingcrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pipeline-item.md) for the provider-specific parameters and requirements.

