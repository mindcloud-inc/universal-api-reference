# Previsto: Update Organization

Updates an existing organization in Previsto.

```
POST https://connect.mindcloud.co/v2/universal/apps/previsto/actions/update-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Previsto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/previsto/actions/update-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/previsto/actions/update-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Previsto organization ID. |
| `name` | string | no | Updated organization name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "apiVersion": "string",
      "appartment": {},
      "baseCurrency": "string",
      "city": "string",
      "countryCode": "string",
      "createdBy": "string",
      "createdDate": "string",
      "email": "ava@example.com",
      "id": "string",
      "languageCode": "string",
      "lastModifiedBy": "string",
      "lastModifiedDate": "string",
      "location": [
        1
      ],
      "name": "Ava Chen",
      "phone": {},
      "postalCode": "string",
      "registrationNo": {},
      "taxRates": [
        {
          "rate": 1,
          "workType": "string"
        }
      ],
      "timeZone": "string",
      "url": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `apiVersion` | string |  |
| `appartment` | object |  |
| `baseCurrency` | string |  |
| `city` | string |  |
| `countryCode` | string |  |
| `createdBy` | string |  |
| `createdDate` | string |  |
| `email` | string |  |
| `id` | string |  |
| `languageCode` | string |  |
| `lastModifiedBy` | string |  |
| `lastModifiedDate` | string |  |
| `location[]` | number |  |
| `name` | string |  |
| `phone` | object |  |
| `postalCode` | string |  |
| `registrationNo` | object |  |
| `taxRates[].rate` | number |  |
| `taxRates[].workType` | string |  |
| `timeZone` | string |  |
| `url` | object |  |

## Native endpoint

Through the native Previsto API, this operation is `PUT /organizations/:id` (base URL `https://api.previsto.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-organization.md) for the provider-specific parameters and requirements.

