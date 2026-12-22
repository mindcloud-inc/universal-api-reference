# ServiceM8: Get Staff Member



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-staff-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceM8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-staff-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/get-staff-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID of the Staff Member |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": 1,
      "canReceivePushNotification": 1,
      "color": "string",
      "customIconUrl": "https://example.com",
      "editDate": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "first": "string",
      "geoTimestamp": "2026-05-07T12:00:00.000Z",
      "hideFromSchedule": 1,
      "jobTitle": "string",
      "labourMaterialUuid": "string",
      "last": "string",
      "lat": 1,
      "lng": 1,
      "mobile": "string",
      "navigatingExpiryTimestamp": "2026-05-07T12:00:00.000Z",
      "navigatingTimestamp": "2026-05-07T12:00:00.000Z",
      "navigatingToJobUuid": "string",
      "securityRoleUuid": "string",
      "statusMessage": "string",
      "statusMessageTimestamp": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number |  |
| `canReceivePushNotification` | number |  |
| `color` | string |  |
| `customIconUrl` | string |  |
| `editDate` | date |  |
| `email` | string |  |
| `first` | string |  |
| `geoTimestamp` | date |  |
| `hideFromSchedule` | number |  |
| `jobTitle` | string |  |
| `labourMaterialUuid` | string |  |
| `last` | string |  |
| `lat` | number |  |
| `lng` | number |  |
| `mobile` | string |  |
| `navigatingExpiryTimestamp` | date |  |
| `navigatingTimestamp` | date |  |
| `navigatingToJobUuid` | string |  |
| `securityRoleUuid` | string |  |
| `statusMessage` | string |  |
| `statusMessageTimestamp` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native ServiceM8 API, this operation is `GET /api_1.0/staff/:uuid.json` (base URL `https://api.servicem8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-staff-member.md) for the provider-specific parameters and requirements.

