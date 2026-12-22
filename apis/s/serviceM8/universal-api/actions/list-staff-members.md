# ServiceM8: List Staff Members



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/list-staff-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceM8 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/list-staff-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/list-staff-members/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Example: `active eq 1`. |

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
      "editDate": "string",
      "email": "ava@example.com",
      "first": "string",
      "geoTimestamp": "string",
      "hideFromSchedule": 1,
      "jobTitle": "string",
      "labourMaterialUuid": "string",
      "last": "string",
      "lat": 1,
      "lng": 1,
      "mobile": "string",
      "navigatingExpiryTimestamp": "string",
      "navigatingTimestamp": "string",
      "navigatingToJobUuid": "string",
      "securityRoleUuid": "string",
      "statusMessage": "string",
      "statusMessageTimestamp": "string",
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
| `editDate` | string |  |
| `email` | string |  |
| `first` | string |  |
| `geoTimestamp` | string |  |
| `hideFromSchedule` | number |  |
| `jobTitle` | string |  |
| `labourMaterialUuid` | string |  |
| `last` | string |  |
| `lat` | number |  |
| `lng` | number |  |
| `mobile` | string |  |
| `navigatingExpiryTimestamp` | string |  |
| `navigatingTimestamp` | string |  |
| `navigatingToJobUuid` | string |  |
| `securityRoleUuid` | string |  |
| `statusMessage` | string |  |
| `statusMessageTimestamp` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native ServiceM8 API, this operation is `GET /api_1.0/staff.json` (base URL `https://api.servicem8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-staff-members.md) for the provider-specific parameters and requirements.

