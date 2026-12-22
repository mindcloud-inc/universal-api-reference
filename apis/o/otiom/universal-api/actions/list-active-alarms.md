# Otiom: List Active Alarms

Retrieves active alarms from Otiom.

```
POST https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-active-alarms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Otiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-active-alarms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-active-alarms/run', {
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
      "activate_date": "string",
      "active": true,
      "deactivate_date": "string",
      "id": 1,
      "patient": 1,
      "patient_name": "Ava Chen",
      "profiles_accepted": [
        "string"
      ],
      "profiles_declined": [
        "string"
      ],
      "tracks": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activate_date` | string |  |
| `active` | boolean |  |
| `deactivate_date` | string |  |
| `id` | number |  |
| `patient` | number |  |
| `patient_name` | string |  |
| `profiles_accepted` | array |  |
| `profiles_declined` | array |  |
| `tracks` | array |  |

## Native endpoint

Through the native Otiom API, this operation is `GET /api/alarms/active/` (base URL `https://api.otiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-alarms.md) for the provider-specific parameters and requirements.

