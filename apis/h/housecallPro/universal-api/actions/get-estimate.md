# Housecall Pro: Get Estimate



```
POST https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-estimate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Housecall Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-estimate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "estimateId": "csr_48c56f1d6e304fd3bd64069968d58d3b"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-estimate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "estimateId": "csr_48c56f1d6e304fd3bd64069968d58d3b"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `estimateId` | string | yes | Estimate identifier. Example: `csr_48c56f1d6e304fd3bd64069968d58d3b`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | list<string> | no | Array of strings to expand response body. One of: `attachments`. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "assignedEmployees": [
        {}
      ],
      "companyId": "string",
      "companyName": "Ava Chen",
      "createdAt": "string",
      "customer": {},
      "estimateFields": {},
      "estimateNumber": "string",
      "id": "string",
      "leadSource": "string",
      "options": [
        {}
      ],
      "schedule": {},
      "updatedAt": "string",
      "workStatus": "string",
      "workTimestamps": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `assignedEmployees` | array<object> |  |
| `companyId` | string |  |
| `companyName` | string |  |
| `createdAt` | string |  |
| `customer` | object |  |
| `estimateFields` | object |  |
| `estimateNumber` | string |  |
| `id` | string |  |
| `leadSource` | string |  |
| `options` | array<object> |  |
| `schedule` | object |  |
| `updatedAt` | string |  |
| `workStatus` | string |  |
| `workTimestamps` | object |  |

## Native endpoint

Through the native Housecall Pro API, this operation is `GET /estimates/:estimate_id` (base URL `https://api.housecallpro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-estimate.md) for the provider-specific parameters and requirements.

