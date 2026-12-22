# ServiceTitan: Get Business Units



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-business-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-business-units/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-business-units/run', {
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
| `active` | boolean | no |  |
| `includeTotal` | boolean | no |  |
| `modifiedOnOrAfter` | string | no |  |
| `name` | string | no |  |
| `createdBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `externalDataApplicationGuid` | string | no |  |
| `ids` | string | no |  |
| `modifiedBefore` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "officialName": "Ava Chen",
      "active": true,
      "email": "ava@example.com",
      "phoneNumber": "string",
      "currency": "string",
      "address": "string",
      "invoiceHeader": "string",
      "invoiceMessage": "string",
      "defaultTaxRate": 1,
      "authorizationParagraph": "string",
      "acknowledgementParagraph": "string",
      "conceptCode": "string",
      "division": {
        "id": 1,
        "name": "Ava Chen"
      },
      "tenant": {
        "conceptCode": "string",
        "id": 1,
        "modifiedOn": "string",
        "name": "Ava Chen"
      },
      "tagTypeIds": [
        "string"
      ],
      "materialSku": {},
      "quickbooksClass": {},
      "accountCode": {},
      "franchiseId": {},
      "corporateContractNumber": {},
      "trade": {},
      "externalData": {},
      "certifiedSentriconSpecialistCode": {},
      "createdOn": "string",
      "modifiedOn": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `name` | string |  |
| `officialName` | string |  |
| `active` | boolean |  |
| `email` | string |  |
| `phoneNumber` | string |  |
| `currency` | string |  |
| `address` | string |  |
| `invoiceHeader` | string |  |
| `invoiceMessage` | string |  |
| `defaultTaxRate` | number |  |
| `authorizationParagraph` | string |  |
| `acknowledgementParagraph` | string |  |
| `conceptCode` | string |  |
| `division` | object |  |
| `tenant` | object |  |
| `tagTypeIds` | array |  |
| `materialSku` | object |  |
| `quickbooksClass` | object |  |
| `accountCode` | object |  |
| `franchiseId` | object |  |
| `corporateContractNumber` | object |  |
| `trade` | object |  |
| `externalData` | object |  |
| `certifiedSentriconSpecialistCode` | object |  |
| `createdOn` | string |  |
| `modifiedOn` | string |  |
| `division.id` | number |  |
| `division.name` | string |  |
| `tenant.conceptCode` | string |  |
| `tenant.id` | number |  |
| `tenant.modifiedOn` | string |  |
| `tenant.name` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET settings/v2/tenant/{{credentials.tenant}}/business-units` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-business-units.md) for the provider-specific parameters and requirements.

