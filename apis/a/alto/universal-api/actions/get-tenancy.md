# Alto: Get Tenancy

Retrieves a tenancy from Alto by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-tenancy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-tenancy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tenancyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-tenancy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tenancyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tenancyId` | string | yes | Unique Alto tenancy identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branchId": 1,
      "currencyCode": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "propertyId": 1,
      "rent": 1,
      "rentalFrequency": "string",
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branchId` | number |  |
| `currencyCode` | string |  |
| `endDate` | date |  |
| `id` | number |  |
| `propertyId` | number |  |
| `rent` | number |  |
| `rentalFrequency` | string |  |
| `startDate` | date |  |

## Native endpoint

Through the native Alto API, this operation is `GET /tenancies/:tenancyId` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tenancy.md) for the provider-specific parameters and requirements.

