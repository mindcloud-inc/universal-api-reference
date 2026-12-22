# EzzyCRM: List Leads



```
POST https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EzzyCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipelineId": 1,
    "userId": 1,
    "fromDate": "03/01/2026",
    "toDate": "03/31/2026"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipelineId": 1,
      "userId": 1,
      "fromDate": "03/01/2026",
      "toDate": "03/31/2026"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pipelineId` | number | yes | Only leads within the given pipeline will be returned. |
| `userId` | number | yes | Live testing showed this value must be supplied for the endpoint to resolve, even though the provider docs describe it as optional. |
| `fromDate` | string | yes | Only leads within the given date range will be returned. Example: `03/01/2026`. |
| `toDate` | string | yes | Only leads within the given date range will be returned. Example: `03/31/2026`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address1": "string",
      "address2": "string",
      "city": "string",
      "contactRemark": "string",
      "country": "string",
      "createdOn": "string",
      "currency": "string",
      "customeField": [
        {
          "fieldName": "Ava Chen",
          "value": "string"
        }
      ],
      "dealId": "string",
      "dealTtile": "string",
      "dealValue": "string",
      "emailAddress": "ava@example.com",
      "expectedCloseDate": "string",
      "firstName": "Ava",
      "industry": "string",
      "jobTitle": "string",
      "lastName": "Chen",
      "leadSource": "string",
      "leadStatus": "string",
      "note": [
        "string"
      ],
      "organization": "string",
      "phone": "string",
      "phoneType": "string",
      "pipeLineName": "Ava Chen",
      "stageName": "Ava Chen",
      "state": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `address2` | string |  |
| `city` | string |  |
| `contactRemark` | string |  |
| `country` | string |  |
| `createdOn` | string |  |
| `currency` | string |  |
| `customeField` | array<object> |  |
| `customeField[].fieldName` | string |  |
| `customeField[].value` | string |  |
| `dealId` | string |  |
| `dealTtile` | string |  |
| `dealValue` | string |  |
| `emailAddress` | string |  |
| `expectedCloseDate` | string |  |
| `firstName` | string |  |
| `industry` | string |  |
| `jobTitle` | string |  |
| `lastName` | string |  |
| `leadSource` | string |  |
| `leadStatus` | string |  |
| `note` | array<string> |  |
| `organization` | string |  |
| `phone` | string |  |
| `phoneType` | string |  |
| `pipeLineName` | string |  |
| `stageName` | string |  |
| `state` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native EzzyCRM API, this operation is `GET /api/getallleads` (base URL `https://ezzycrm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

