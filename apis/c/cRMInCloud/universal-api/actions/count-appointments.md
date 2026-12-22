# CRM in Cloud: Count appointments

Retrieves the number of appointments in CRM in Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/count-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CRM in Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/count-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/count-appointments/run', {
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
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | number | Count returned by CRM in Cloud. |

## Native endpoint

Through the native CRM in Cloud API, this operation is `GET /Appointment/Count` (base URL `https://app.crmincloud.it/api/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-appointments.md) for the provider-specific parameters and requirements.

