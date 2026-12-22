# CRM in Cloud: Get new appointment instance

Retrieves a new appointment template from CRM in Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/get-new-appointment-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CRM in Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/get-new-appointment-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/get-new-appointment-instance/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `endDate` | date |  |
| `id` | number |  |
| `startDate` | date |  |
| `subject` | string |  |

## Native endpoint

Through the native CRM in Cloud API, this operation is `GET /Appointment/GetNewInstance` (base URL `https://app.crmincloud.it/api/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-new-appointment-instance.md) for the provider-specific parameters and requirements.

