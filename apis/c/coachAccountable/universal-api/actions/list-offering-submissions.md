# CoachAccountable: List Offering Submissions

Retrieves offering submissions from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-submissions/run', {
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
| `clientId` | number | no | Filter Offering Submissions by Client. |
| `offeringId` | number | no | Filter Offering Submissions by Offering. |
| `name` | string | no | Filter Offering Submissions by Offering by name, supports partial matching on prefix. |
| `dateFrom` | date | no | Set to restrict Offering Submissions returned to those at or after the provided value. |
| `dateTo` | date | no | Set to restrict Offering Submissions returned to those at or before the provided value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountPaid": 1,
      "clientEmail": "ava@example.com",
      "ClientID": 1,
      "ClientInvoiceID": 1,
      "clientName": "Ava Chen",
      "dateAdded": "2026-05-07T12:00:00.000Z",
      "ID": 1,
      "OfferingID": 1,
      "offeringName": "Ava Chen",
      "trackingData": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountPaid` | number |  |
| `clientEmail` | string |  |
| `ClientID` | number |  |
| `ClientInvoiceID` | number |  |
| `clientName` | string |  |
| `dateAdded` | date |  |
| `ID` | number |  |
| `OfferingID` | number |  |
| `offeringName` | string |  |
| `trackingData` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-offering-submissions.md) for the provider-specific parameters and requirements.

