# CoachAccountable: Get Client Appointment Settings

Retrieves client appointment settings from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/get-client-appointment-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/get-client-appointment-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/get-client-appointment-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentTypes": "string",
      "attachICSFiles": true,
      "isAllGenerallyAvailable": true,
      "selfSchedulingEmailConfirmations": true,
      "selfSchedulingRule": "string",
      "specificSet": [
        {
          "CoachID": 1,
          "coachName": "Ava Chen",
          "ID": 1,
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentTypes` | string |  |
| `attachICSFiles` | boolean |  |
| `isAllGenerallyAvailable` | boolean |  |
| `selfSchedulingEmailConfirmations` | boolean |  |
| `selfSchedulingRule` | string |  |
| `specificSet` | array<object> |  |
| `specificSet[].CoachID` | number |  |
| `specificSet[].coachName` | string |  |
| `specificSet[].ID` | number |  |
| `specificSet[].name` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-appointment-settings.md) for the provider-specific parameters and requirements.

