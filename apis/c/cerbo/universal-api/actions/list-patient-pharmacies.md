# Cerbo: List Patient Pharmacies

Retrieves patient pharmacies from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-pharmacies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-pharmacies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "patient_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-pharmacies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "patient_id": 1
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedby": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "note": "string",
      "object": "string",
      "pharmacy_details": {},
      "pharmacy_id": 1,
      "priority_order": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedby` | number |  |
| `created` | date |  |
| `id` | number |  |
| `note` | string |  |
| `object` | string |  |
| `pharmacy_details` | object |  |
| `pharmacy_id` | number |  |
| `priority_order` | number |  |

## Native endpoint

Through the native Cerbo API, this operation is `GET /patients/:patient_id/pharmacies` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-patient-pharmacies.md) for the provider-specific parameters and requirements.

