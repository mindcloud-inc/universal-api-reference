# Cerbo: Delete Patient Specialist

Deletes a patient specialist from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-patient-specialist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-patient-specialist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "patient_id": 1,
    "patient_specialist_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-patient-specialist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "patient_id": 1,
      "patient_specialist_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `patient_id` | number | yes | The patient ID |
| `patient_specialist_id` | number | yes | The patient-specialist association ID (not the specialist ID) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Cerbo API, this operation is `DELETE /patients/:patient_id/specialists/:patient_specialist_id` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-patient-specialist.md) for the provider-specific parameters and requirements.

