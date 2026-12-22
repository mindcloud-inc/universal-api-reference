# Aspire: List Equipment Model Service Schedules

Retrieves equipment model service schedules from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-equipment-model-service-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-equipment-model-service-schedules/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-equipment-model-service-schedules/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Active": true,
      "CreatedByUserID": 1,
      "CreatedByUserName": "Ava Chen",
      "CreatedDateTime": "2026-05-07T12:00:00.000Z",
      "EquipmentModelID": 1,
      "EquipmentModelServiceScheduleID": 1,
      "EquipmentServiceTagID": 1,
      "LastModifiedByUserID": 1,
      "LastModifiedByUserName": "Ava Chen",
      "LastModifiedDateTime": "2026-05-07T12:00:00.000Z",
      "ModelName": "Ava Chen",
      "Reoccurring": true,
      "ServiceScheduleCalendarType": "string",
      "ServiceScheduleCost": 1,
      "ServiceScheduleHours": 1,
      "ServiceScheduleType": "string",
      "ServiceScheduleValue": 1,
      "ServiceTagName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | boolean |  |
| `CreatedByUserID` | number |  |
| `CreatedByUserName` | string |  |
| `CreatedDateTime` | date |  |
| `EquipmentModelID` | number |  |
| `EquipmentModelServiceScheduleID` | number |  |
| `EquipmentServiceTagID` | number |  |
| `LastModifiedByUserID` | number |  |
| `LastModifiedByUserName` | string |  |
| `LastModifiedDateTime` | date |  |
| `ModelName` | string |  |
| `Reoccurring` | boolean |  |
| `ServiceScheduleCalendarType` | string |  |
| `ServiceScheduleCost` | number |  |
| `ServiceScheduleHours` | number |  |
| `ServiceScheduleType` | string |  |
| `ServiceScheduleValue` | number |  |
| `ServiceTagName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET EquipmentModelServiceSchedules` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-equipment-model-service-schedules.md) for the provider-specific parameters and requirements.

