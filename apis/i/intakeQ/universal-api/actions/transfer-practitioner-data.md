# IntakeQ: Transfer Practitioner Data

Transfers practitioner data in IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/transfer-practitioner-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/transfer-practitioner-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/transfer-practitioner-data/run', {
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
      "destinationPractitionerId": "string",
      "sourcePractitionerId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinationPractitionerId` | string |  |
| `sourcePractitionerId` | string |  |

## Native endpoint

Through the native IntakeQ API, this operation is `POST /practitioners/{sourcePractitionerId}/transferData/{destinationPractitionerId}` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transfer-practitioner-data.md) for the provider-specific parameters and requirements.

