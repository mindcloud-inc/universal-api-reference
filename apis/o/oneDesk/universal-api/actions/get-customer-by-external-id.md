# OneDesk: Get Customer By External ID

Retrieves a customer by external ID from OneDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-customer-by-external-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-customer-by-external-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "externalId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-customer-by-external-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "externalId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalId` | string | yes | External ID of the customer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "address1": {},
        "address2": {},
        "city": {},
        "country": {},
        "state": {},
        "zip": {}
      },
      "created": "2026-05-07T12:00:00.000Z",
      "customerOrganization": "string",
      "customerType": "string",
      "externalId": "string",
      "id": 1,
      "priority": 1,
      "profile": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "language": {},
        "lastName": "Chen",
        "phoneWork": {},
        "title": {}
      },
      "registered": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.address1` | object |  |
| `address.address2` | object |  |
| `address.city` | object |  |
| `address.country` | object |  |
| `address.state` | object |  |
| `address.zip` | object |  |
| `created` | date |  |
| `customerOrganization` | string |  |
| `customerType` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `priority` | number |  |
| `profile.email` | string |  |
| `profile.firstName` | string |  |
| `profile.language` | object |  |
| `profile.lastName` | string |  |
| `profile.phoneWork` | object |  |
| `profile.title` | object |  |
| `registered` | boolean |  |

## Native endpoint

Through the native OneDesk API, this operation is `GET /rest/public/customers/externalId/:externalId` (base URL `https://app.onedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-by-external-id.md) for the provider-specific parameters and requirements.

