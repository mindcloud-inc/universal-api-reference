# Availity: Get Professional Cost Estimate

Retrieves a professional cost estimate from Availity.

```
POST https://connect.mindcloud.co/v2/universal/apps/availity/actions/get-professional-cost-estimate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Availity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/availity/actions/get-professional-cost-estimate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "efe8b6ab-e47d-4975-aa73-adda35311850"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/availity/actions/get-professional-cost-estimate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "efe8b6ab-e47d-4975-aa73-adda35311850"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique response ID from the initial PCE 2.0 professional cost estimate request. Example: `efe8b6ab-e47d-4975-aa73-adda35311850`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "result": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDt` | date | Creation timestamp returned by Availity. |
| `id` | string | Patient cost estimate response identifier. |
| `result` | object | Completed professional cost estimate result details. |
| `status` | string | Processing or completion status. |

## Native endpoint

Through the native Availity API, this operation is `GET /availity/v2/patient-cost-estimates/prof/{id}` (base URL `https://api.availity.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-professional-cost-estimate.md) for the provider-specific parameters and requirements.

