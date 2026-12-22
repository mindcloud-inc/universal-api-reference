# Better Proposals: Get Proposal Details

Retrieves proposal details from Better Proposals.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-proposal-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Proposals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-proposal-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "proposalId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-proposal-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "proposalId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `proposalId` | string | yes | The Better Proposals proposal ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvedDate": "2026-05-07T12:00:00.000Z",
      "archived": "string",
      "brandID": "string",
      "companyCRMID": {},
      "companyID": "string",
      "coverHeadline": "string",
      "coverID": "string",
      "coverSubheader": "string",
      "customerJourneyID": {},
      "dateArchived": "2026-05-07T12:00:00.000Z",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateDeleted": "2026-05-07T12:00:00.000Z",
      "dateEdited": "2026-05-07T12:00:00.000Z",
      "dateMarkedDead": "2026-05-07T12:00:00.000Z",
      "dateSent": "2026-05-07T12:00:00.000Z",
      "deleted": "string",
      "description": {},
      "id": "string",
      "markDead": "string",
      "originalDateSent": "2026-05-07T12:00:00.000Z",
      "paid": "string",
      "personalMessage": {},
      "preview": "string",
      "proposalView": "string",
      "quoteID": "string",
      "signed": "string",
      "signedDate": "2026-05-07T12:00:00.000Z",
      "signedName": {},
      "signedTime": {},
      "subjectLine": {},
      "tax": "string",
      "taxAmount": {},
      "taxLabel": "string",
      "templateID": "string",
      "typeID": "string",
      "viewType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvedDate` | date |  |
| `archived` | string |  |
| `brandID` | string |  |
| `companyCRMID` | object |  |
| `companyID` | string |  |
| `coverHeadline` | string |  |
| `coverID` | string |  |
| `coverSubheader` | string |  |
| `customerJourneyID` | object |  |
| `dateArchived` | date |  |
| `dateCreated` | date |  |
| `dateDeleted` | date |  |
| `dateEdited` | date |  |
| `dateMarkedDead` | date |  |
| `dateSent` | date |  |
| `deleted` | string |  |
| `description` | object |  |
| `id` | string |  |
| `markDead` | string |  |
| `originalDateSent` | date |  |
| `paid` | string |  |
| `personalMessage` | object |  |
| `preview` | string |  |
| `proposalView` | string |  |
| `quoteID` | string |  |
| `signed` | string |  |
| `signedDate` | date |  |
| `signedName` | object |  |
| `signedTime` | object |  |
| `subjectLine` | object |  |
| `tax` | string |  |
| `taxAmount` | object |  |
| `taxLabel` | string |  |
| `templateID` | string |  |
| `typeID` | string |  |
| `viewType` | string |  |

## Native endpoint

Through the native Better Proposals API, this operation is `GET /proposal/:PROPOSAL_ID` (base URL `https://api.betterproposals.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-proposal-details.md) for the provider-specific parameters and requirements.

