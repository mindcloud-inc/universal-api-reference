# Moxie: Search Clients

Finds clients in Moxie.

```
POST https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moxie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Moxie"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Moxie"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search text for matching clients. Example: `Moxie`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "address1": "string",
      "archive": true,
      "city": "string",
      "clientType": "string",
      "color": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "hourlyAmount": 1,
      "id": "string",
      "leadGenArchived": true,
      "locality": "string",
      "name": "Ava Chen",
      "paymentTerms": {
        "depositAmount": 1,
        "depositType": "string",
        "latePaymentFee": 1,
        "paymentDays": 1,
        "whoPaysCardFees": "string"
      },
      "peppolCompliant": true,
      "phone": "string",
      "postal": "string",
      "roundingIncrement": 1,
      "sampleData": true,
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `address1` | string |  |
| `archive` | boolean |  |
| `city` | string |  |
| `clientType` | string |  |
| `color` | string |  |
| `created` | date |  |
| `hourlyAmount` | number |  |
| `id` | string |  |
| `leadGenArchived` | boolean |  |
| `locality` | string |  |
| `name` | string |  |
| `paymentTerms.depositAmount` | number |  |
| `paymentTerms.depositType` | string |  |
| `paymentTerms.latePaymentFee` | number |  |
| `paymentTerms.paymentDays` | number |  |
| `paymentTerms.whoPaysCardFees` | string |  |
| `peppolCompliant` | boolean |  |
| `phone` | string |  |
| `postal` | string |  |
| `roundingIncrement` | number |  |
| `sampleData` | boolean |  |
| `website` | string |  |

## Native endpoint

Through the native Moxie API, this operation is `GET /action/clients/search` (base URL `https://pod01.withmoxie.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-clients.md) for the provider-specific parameters and requirements.

