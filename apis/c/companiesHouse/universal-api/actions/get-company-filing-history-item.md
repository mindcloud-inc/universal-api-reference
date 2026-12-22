# Companies House: Get Company Filing History Item

Retrieves a company filing history item from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-filing-history-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-filing-history-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "string",
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-filing-history-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "string",
      "transactionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyNumber` | string | yes | The company number. |
| `transactionId` | string | yes | The filing transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": [
        "string"
      ],
      "barcode": "string",
      "category": "string",
      "date": "string",
      "description": "string",
      "links": {},
      "pages": 1,
      "paper_filed": true,
      "transaction_id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations` | array |  |
| `barcode` | string |  |
| `category` | string |  |
| `date` | string |  |
| `description` | string |  |
| `links` | object |  |
| `pages` | number |  |
| `paper_filed` | boolean |  |
| `transaction_id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/filing-history/:transaction_id` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-filing-history-item.md) for the provider-specific parameters and requirements.

