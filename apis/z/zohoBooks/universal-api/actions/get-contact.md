# Zoho Books: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Books `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | Unique identifier of the contact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "achSupported": true,
      "billingAddress": {},
      "companyName": "Ava Chen",
      "contactId": "string",
      "contactName": "Ava Chen",
      "contactPersons": [
        {}
      ],
      "contactType": "string",
      "createdDate": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "currencyCode": "string",
      "currencySymbol": "string",
      "customerSubType": "string",
      "customFieldHash": {},
      "customFields": [
        {}
      ],
      "email": "ava@example.com",
      "lastModifiedTime": "2026-05-07T12:00:00.000Z",
      "mobile": "string",
      "notes": "string",
      "paymentTerms": 1,
      "paymentTermsLabel": "string",
      "phone": "string",
      "salesChannel": "string",
      "shippingAddress": {},
      "status": "string",
      "tags": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `achSupported` | boolean |  |
| `billingAddress` | object |  |
| `companyName` | string |  |
| `contactId` | string |  |
| `contactName` | string |  |
| `contactPersons` | array<object> |  |
| `contactType` | string |  |
| `createdDate` | string |  |
| `createdTime` | date |  |
| `currencyCode` | string |  |
| `currencySymbol` | string |  |
| `customerSubType` | string |  |
| `customFieldHash` | object |  |
| `customFields` | array<object> |  |
| `email` | string |  |
| `lastModifiedTime` | date |  |
| `mobile` | string |  |
| `notes` | string |  |
| `paymentTerms` | number |  |
| `paymentTermsLabel` | string |  |
| `phone` | string |  |
| `salesChannel` | string |  |
| `shippingAddress` | object |  |
| `status` | string |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native Zoho Books API, this operation is `GET /contacts/:contact_id` (base URL `https://www.zohoapis.com/books/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

