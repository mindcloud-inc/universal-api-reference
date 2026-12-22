# TMetric: List Time Tracking Statuses



```
POST https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/list-time-tracking-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/list-time-tracking-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/list-time-tracking-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace identifier. |
| `teamId` | number | no | Optional team identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeTimer": {
        "endTime": "2026-05-07T12:00:00.000Z",
        "id": 1,
        "isBillable": true,
        "isInvoiced": true,
        "note": "string",
        "project": {
          "iconUrl": "https://example.com",
          "id": 1,
          "invoiceMethod": "string",
          "isBillable": true,
          "name": "Ava Chen",
          "status": "string"
        },
        "startTime": "2026-05-07T12:00:00.000Z",
        "task": {
          "id": 1,
          "name": "Ava Chen"
        }
      },
      "startTime": "2026-05-07T12:00:00.000Z",
      "timeZone": {
        "currentOffset": 1,
        "displayName": "Ava Chen",
        "id": "string",
        "summerOffset": 1,
        "winterOffset": 1
      },
      "totalSeconds": 1,
      "user": {
        "iconUrl": "https://example.com",
        "id": 1,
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
| `activeTimer.endTime` | date |  |
| `activeTimer.id` | number |  |
| `activeTimer.isBillable` | boolean |  |
| `activeTimer.isInvoiced` | boolean |  |
| `activeTimer.note` | string |  |
| `activeTimer.project.iconUrl` | string |  |
| `activeTimer.project.id` | number |  |
| `activeTimer.project.invoiceMethod` | string |  |
| `activeTimer.project.isBillable` | boolean |  |
| `activeTimer.project.name` | string |  |
| `activeTimer.project.status` | string |  |
| `activeTimer.startTime` | date |  |
| `activeTimer.task.id` | number |  |
| `activeTimer.task.name` | string |  |
| `startTime` | date |  |
| `timeZone.currentOffset` | number |  |
| `timeZone.displayName` | string |  |
| `timeZone.id` | string |  |
| `timeZone.summerOffset` | number |  |
| `timeZone.winterOffset` | number |  |
| `totalSeconds` | number |  |
| `user.iconUrl` | string |  |
| `user.id` | number |  |
| `user.name` | string |  |

## Native endpoint

Through the native TMetric API, this operation is `GET /accounts/:accountId/timeentries/statuses` (base URL `https://app.tmetric.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-tracking-statuses.md) for the provider-specific parameters and requirements.

