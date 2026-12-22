# Better Proposals: List New Proposals

Retrieves new proposals from Better Proposals.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/list-new-proposals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Proposals `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/list-new-proposals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/list-new-proposals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number. Default: 1. Default: `1`. |
| `perPage` | number | no | Results per page. Default: 10. Default: `10`. |
| `documentTypeId` | string | no | DocumentTypeID for filtering. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annualTotal": {},
      "brandID": "string",
      "companyCRMID": {},
      "companyName": "Ava Chen",
      "coverID": "string",
      "cRMOpportunityID": {},
      "currencyCode": "string",
      "currencyName": "Ava Chen",
      "currencySymbol": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "description": {},
      "id": "string",
      "monthlyTotal": {},
      "oneOffTotal": {},
      "preview": "string",
      "proposalView": "string",
      "quarterlyTotal": {},
      "quoteID": "string",
      "taxName": "Ava Chen",
      "taxPercentage": {},
      "typeID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annualTotal` | object |  |
| `brandID` | string |  |
| `companyCRMID` | object |  |
| `companyName` | string |  |
| `coverID` | string |  |
| `cRMOpportunityID` | object |  |
| `currencyCode` | string |  |
| `currencyName` | string |  |
| `currencySymbol` | string |  |
| `dateCreated` | date |  |
| `description` | object |  |
| `id` | string |  |
| `monthlyTotal` | object |  |
| `oneOffTotal` | object |  |
| `preview` | string |  |
| `proposalView` | string |  |
| `quarterlyTotal` | object |  |
| `quoteID` | string |  |
| `taxName` | string |  |
| `taxPercentage` | object |  |
| `typeID` | string |  |

## Native endpoint

Through the native Better Proposals API, this operation is `GET /proposal/new` (base URL `https://api.betterproposals.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-new-proposals.md) for the provider-specific parameters and requirements.

