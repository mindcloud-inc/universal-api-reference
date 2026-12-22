# Atera: Find alerts

Finds alerts in Atera.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-alerts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-alerts/run', {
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
| `alertStatus` | string | no | Filter alerts by status. Example: `Open`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AdditionalInfo": "string",
      "AgentId": 1,
      "AlertCategoryID": "string",
      "AlertID": 1,
      "AlertMessage": "string",
      "Archived": true,
      "ArchivedDate": "string",
      "Code": 1,
      "Created": "string",
      "CustomerID": 1,
      "CustomerName": "Ava Chen",
      "DeviceGuid": "string",
      "DeviceName": "Ava Chen",
      "FolderID": 1,
      "MessageTemplate": "string",
      "PollingCyclesCount": 1,
      "Severity": "string",
      "SnoozedEndDate": "string",
      "Source": "string",
      "ThresholdValue1": "string",
      "ThresholdValue2": "string",
      "ThresholdValue3": "string",
      "ThresholdValue4": "string",
      "ThresholdValue5": "string",
      "TicketID": 1,
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AdditionalInfo` | string | Additional provider details. |
| `AgentId` | number | Associated agent ID. |
| `AlertCategoryID` | string | Alert category. |
| `AlertID` | number | Atera alert ID. |
| `AlertMessage` | string | Rendered alert message. |
| `Archived` | boolean | Whether the alert is archived. |
| `ArchivedDate` | string | Archived timestamp. |
| `Code` | number | Provider alert code. |
| `Created` | string | Alert creation timestamp. |
| `CustomerID` | number | Owning customer ID. |
| `CustomerName` | string | Owning customer name. |
| `DeviceGuid` | string | Associated device GUID. |
| `DeviceName` | string | Associated device name. |
| `FolderID` | number | Folder ID, when present. |
| `MessageTemplate` | string | Underlying message template. |
| `PollingCyclesCount` | number | Polling cycle count. |
| `Severity` | string | Alert severity. |
| `SnoozedEndDate` | string | Snooze expiry timestamp. |
| `Source` | string | Alert source. |
| `ThresholdValue1` | string | First threshold value. |
| `ThresholdValue2` | string | Second threshold value. |
| `ThresholdValue3` | string | Third threshold value. |
| `ThresholdValue4` | string | Fourth threshold value. |
| `ThresholdValue5` | string | Fifth threshold value. |
| `TicketID` | number | Linked ticket ID, when present. |
| `Title` | string | Alert title. |

## Native endpoint

Through the native Atera API, this operation is `GET /api/v3/alerts` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-alerts.md) for the provider-specific parameters and requirements.

