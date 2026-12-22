# JustCall: Update User Availability

Updates user availability in JustCall.

```
POST https://connect.mindcloud.co/v2/universal/apps/justCall/actions/update-user-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JustCall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/justCall/actions/update-user-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": 1,
    "isAvailable": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/justCall/actions/update-user-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": 1,
      "isAvailable": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | number | yes | The JustCall agent ID whose availability should be updated. |
| `isAvailable` | boolean | yes | Whether the user is available. |
| `unavailabilityReason` | string | no | Reason shown when the user is unavailable. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |

## Native endpoint

Through the native JustCall API, this operation is `PUT /v2.1/users/availability` (base URL `https://api.justcall.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-availability.md) for the provider-specific parameters and requirements.

