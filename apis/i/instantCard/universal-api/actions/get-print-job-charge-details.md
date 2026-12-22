# InstantCard: Get Print Job Charge Details

Retrieves submitted print job charge details from InstantCard.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-print-job-charge-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InstantCard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-print-job-charge-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "20003827",
    "id": "1614262"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-print-job-charge-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "20003827",
      "id": "1614262"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | Organization ID from your InstantCard account. Example: `20003827`. |
| `id` | number | yes | ID of the print job to inspect. Example: `1614262`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "has_balance": true,
      "items": [
        {}
      ],
      "job_total_cost": "string",
      "shipping_cost": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_balance` | boolean |  |
| `items` | array<object> |  |
| `job_total_cost` | string |  |
| `shipping_cost` | string |  |

## Native endpoint

Through the native InstantCard API, this operation is `GET /api/v2/organizations/:organizationId/print_jobs/:id/charge_details` (base URL `https://core.instantcard.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-print-job-charge-details.md) for the provider-specific parameters and requirements.

