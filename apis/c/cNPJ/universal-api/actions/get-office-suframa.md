# CNPJá: Get Office SUFRAMA

Retrieves office SUFRAMA details from CNPJá.

```
POST https://connect.mindcloud.co/v2/universal/apps/cNPJ/actions/get-office-suframa/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CNPJá `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cNPJ/actions/get-office-suframa/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxId": "04337168000148"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cNPJ/actions/get-office-suframa/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxId": "04337168000148"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxId` | string | yes | CNPJ number without punctuation. Example: `04337168000148`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "city": "string",
        "country": {
          "id": 1,
          "name": "Ava Chen"
        },
        "details": "string",
        "district": "string",
        "municipality": 1,
        "number": "string",
        "state": "string",
        "street": "string",
        "zip": "string"
      },
      "alias": "string",
      "company": {
        "equity": 1,
        "id": 1,
        "members": [
          {
            "person": {
              "age": "string",
              "id": "string",
              "name": "Ava Chen",
              "taxId": "string",
              "type": "string"
            },
            "role": {
              "id": 1,
              "text": "string"
            },
            "since": "string"
          }
        ],
        "name": "Ava Chen",
        "nature": {
          "id": 1,
          "text": "string"
        },
        "size": {
          "acronym": "string",
          "id": 1,
          "text": "string"
        }
      },
      "emails": [
        {
          "address": "ava@example.com",
          "domain": "ava@example.com",
          "ownership": "ava@example.com"
        }
      ],
      "founded": "string",
      "head": true,
      "mainActivity": {
        "id": 1,
        "text": "string"
      },
      "phones": [
        {
          "area": "string",
          "number": "string",
          "type": "string"
        }
      ],
      "sideActivities": [
        {
          "id": 1,
          "text": "string"
        }
      ],
      "status": {
        "id": 1,
        "text": "string"
      },
      "statusDate": "string",
      "suframa": [
        {
          "approvalDate": "string",
          "approved": true,
          "incentives": [
            {
              "basis": "string",
              "benefit": "string",
              "purpose": "string",
              "tribute": "string"
            }
          ],
          "number": "string",
          "since": "string",
          "status": {
            "id": 1,
            "text": "string"
          }
        }
      ],
      "taxId": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.city` | string |  |
| `address.country.id` | number |  |
| `address.country.name` | string |  |
| `address.details` | string |  |
| `address.district` | string |  |
| `address.municipality` | number |  |
| `address.number` | string |  |
| `address.state` | string |  |
| `address.street` | string |  |
| `address.zip` | string |  |
| `alias` | string |  |
| `company.equity` | number |  |
| `company.id` | number |  |
| `company.members[].person.age` | string |  |
| `company.members[].person.id` | string |  |
| `company.members[].person.name` | string |  |
| `company.members[].person.taxId` | string |  |
| `company.members[].person.type` | string |  |
| `company.members[].role.id` | number |  |
| `company.members[].role.text` | string |  |
| `company.members[].since` | string |  |
| `company.name` | string |  |
| `company.nature.id` | number |  |
| `company.nature.text` | string |  |
| `company.size.acronym` | string |  |
| `company.size.id` | number |  |
| `company.size.text` | string |  |
| `emails[].address` | string |  |
| `emails[].domain` | string |  |
| `emails[].ownership` | string |  |
| `founded` | string |  |
| `head` | boolean |  |
| `mainActivity.id` | number |  |
| `mainActivity.text` | string |  |
| `phones[].area` | string |  |
| `phones[].number` | string |  |
| `phones[].type` | string |  |
| `sideActivities[].id` | number |  |
| `sideActivities[].text` | string |  |
| `status.id` | number |  |
| `status.text` | string |  |
| `statusDate` | string |  |
| `suframa[].approvalDate` | string |  |
| `suframa[].approved` | boolean |  |
| `suframa[].incentives[].basis` | string |  |
| `suframa[].incentives[].benefit` | string |  |
| `suframa[].incentives[].purpose` | string |  |
| `suframa[].incentives[].tribute` | string |  |
| `suframa[].number` | string |  |
| `suframa[].since` | string |  |
| `suframa[].status.id` | number |  |
| `suframa[].status.text` | string |  |
| `taxId` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native CNPJá API, this operation is `GET /office/:taxId` (base URL `https://api.cnpja.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-office-suframa.md) for the provider-specific parameters and requirements.

