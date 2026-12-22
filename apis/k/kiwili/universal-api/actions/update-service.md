# Kiwili: Update Service

Updates an existing service in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/update-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/update-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/update-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Active` | boolean | no | Whether the service is active. |
| `Billable` | boolean | no | Whether the service is billable. |
| `Name` | string | no | The updated service name. |
| `Rate` | number | no | The updated service rate. |
| `service_id` | number | yes | The Kiwili service ID to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Active": true,
      "Billable": true,
      "Id": 1,
      "Name": "Ava Chen",
      "Rate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | boolean |  |
| `Billable` | boolean |  |
| `Id` | number |  |
| `Name` | string |  |
| `Rate` | number |  |

## Native endpoint

Through the native Kiwili API, this operation is `PUT /service/:service_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-service.md) for the provider-specific parameters and requirements.

