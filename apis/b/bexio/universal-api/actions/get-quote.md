# Bexio: Get Quote

Retrieves a quote from Bexio.

```
POST https://connect.mindcloud.co/v2/universal/apps/bexio/actions/get-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bexio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bexio/actions/get-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quoteId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bexio/actions/get-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quoteId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quoteId` | number | yes | The ID of the quote. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiReference": "string",
      "bankAccountId": 1,
      "contactAddress": "string",
      "contactId": 1,
      "contactSubId": {},
      "currencyId": 1,
      "deliveryAddress": "string",
      "deliveryAddressType": 1,
      "documentNr": "string",
      "footer": "string",
      "header": "string",
      "id": 1,
      "isValidFrom": "2026-05-07T12:00:00.000Z",
      "isValidUntil": "2026-05-07T12:00:00.000Z",
      "kbItemStatusId": 1,
      "kbTermsOfPaymentTemplateId": {},
      "languageId": 1,
      "logopaperId": 1,
      "mwstIsNet": true,
      "mwstType": 1,
      "networkLink": "https://example.com",
      "paymentTypeId": 1,
      "positions": [
        {
          "id": 1,
          "internalPos": 1,
          "isOptional": true,
          "parentId": {},
          "pos": {},
          "showPosNr": true,
          "text": "string",
          "type": "string"
        }
      ],
      "projectId": {},
      "showPositionTaxes": true,
      "showTotal": true,
      "templateSlug": "string",
      "title": "string",
      "total": "string",
      "totalGross": "string",
      "totalNet": "string",
      "totalRoundingDifference": 1,
      "totalTaxes": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "viewedByClientAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiReference` | string |  |
| `bankAccountId` | number |  |
| `contactAddress` | string |  |
| `contactId` | number |  |
| `contactSubId` | object |  |
| `currencyId` | number |  |
| `deliveryAddress` | string |  |
| `deliveryAddressType` | number |  |
| `documentNr` | string |  |
| `footer` | string |  |
| `header` | string |  |
| `id` | number |  |
| `isValidFrom` | date |  |
| `isValidUntil` | date |  |
| `kbItemStatusId` | number |  |
| `kbTermsOfPaymentTemplateId` | object |  |
| `languageId` | number |  |
| `logopaperId` | number |  |
| `mwstIsNet` | boolean |  |
| `mwstType` | number |  |
| `networkLink` | string |  |
| `paymentTypeId` | number |  |
| `positions[].id` | number |  |
| `positions[].internalPos` | number |  |
| `positions[].isOptional` | boolean |  |
| `positions[].parentId` | object |  |
| `positions[].pos` | object |  |
| `positions[].showPosNr` | boolean |  |
| `positions[].text` | string |  |
| `positions[].type` | string |  |
| `projectId` | object |  |
| `showPositionTaxes` | boolean |  |
| `showTotal` | boolean |  |
| `templateSlug` | string |  |
| `title` | string |  |
| `total` | string |  |
| `totalGross` | string |  |
| `totalNet` | string |  |
| `totalRoundingDifference` | number |  |
| `totalTaxes` | string |  |
| `updatedAt` | date |  |
| `userId` | number |  |
| `viewedByClientAt` | date |  |

## Native endpoint

Through the native Bexio API, this operation is `GET /2.0/kb_offer/:quote_id` (base URL `https://api.bexio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quote.md) for the provider-specific parameters and requirements.

