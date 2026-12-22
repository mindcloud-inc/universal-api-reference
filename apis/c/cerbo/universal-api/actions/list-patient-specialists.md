# Cerbo: List Patient Specialists

Retrieves patient specialists from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-specialists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-specialists/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-specialists/run', {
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
      "priority_order": 1,
      "specialist_details": {
        "address1": "string",
        "city": "string",
        "email": "ava@example.com",
        "fax": "string",
        "id": 1,
        "name": "Ava Chen",
        "phone": "string",
        "specialty": "string",
        "state": "string",
        "zip": "string"
      },
      "specialist_id": 1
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
| `priority_order` | number |  |
| `specialist_details` | object |  |
| `specialist_details.address1` | string |  |
| `specialist_details.city` | string |  |
| `specialist_details.email` | string |  |
| `specialist_details.fax` | string |  |
| `specialist_details.id` | number |  |
| `specialist_details.name` | string |  |
| `specialist_details.phone` | string |  |
| `specialist_details.specialty` | string |  |
| `specialist_details.state` | string |  |
| `specialist_details.zip` | string |  |
| `specialist_id` | number |  |

## Native endpoint

Through the native Cerbo API, this operation is `GET /patients/:patient_id/specialists` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-patient-specialists.md) for the provider-specific parameters and requirements.

