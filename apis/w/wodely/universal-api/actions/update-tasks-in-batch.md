# Wodely: Update Tasks in Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-tasks-in-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wodely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-tasks-in-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskGuidList": "DD2A6408A6,E96CB4F5D6",
    "fieldName": "ExternalKey"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-tasks-in-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskGuidList": "DD2A6408A6,E96CB4F5D6",
      "fieldName": "ExternalKey"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskGuidList` | string | yes | Provide one or more Task IDs, separated by commas. Example: `DD2A6408A6,E96CB4F5D6`. |
| `fieldName` | string | yes | Supported fields include Priority, TaskDesc, Requirements, ExternalKey, AmountDue, DeliveryFee, ServiceTime, Capacity, Skills, TemplateId, MerchantId, AfterDateTime, BeforeDateTime, Tag1, Tag2, Tag3, Tag4, Tag5. Example: `ExternalKey`. |
| `fieldValue` | string | no | The new value to apply to the selected field. Example: `mindcloud-updated-key`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Wodely API, this operation is `POST /v2/tasks/bulkupdate` (base URL `https://api.wodely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-tasks-in-batch.md) for the provider-specific parameters and requirements.

