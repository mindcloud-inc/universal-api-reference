# IntakeQ: Query Claims

Retrieves claims from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-claims/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-claims/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-claims/run', {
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
      "diagnosis": [
        "string"
      ],
      "patientAccountNumber": "string",
      "patientFirstName": "Ava",
      "patientLastName": "Chen",
      "payerName": "Ava Chen",
      "procedures": [
        {}
      ],
      "providerFirstName": "Ava",
      "providerLastName": "Chen",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `diagnosis` | array<string> |  |
| `patientAccountNumber` | string |  |
| `patientFirstName` | string |  |
| `patientLastName` | string |  |
| `payerName` | string |  |
| `procedures` | array<object> |  |
| `providerFirstName` | string |  |
| `providerLastName` | string |  |
| `status` | number |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /claims` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-claims.md) for the provider-specific parameters and requirements.

