# Cerbo: List Patient Weight Vitals

Retrieves patient weight vitals from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-weight-vitals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-weight-vitals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-patient-weight-vitals/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `patient_id` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedby": 1,
      "comments": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "date_taken": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "object": "string",
      "pt_id": 1,
      "units": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedby` | number |  |
| `comments` | string |  |
| `created` | date |  |
| `date_taken` | date |  |
| `id` | number |  |
| `object` | string |  |
| `pt_id` | number |  |
| `units` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native Cerbo API, this operation is `GET /patients/:patient_id/vitals/weight` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-patient-weight-vitals.md) for the provider-specific parameters and requirements.

