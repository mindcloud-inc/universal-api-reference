# InflatableOffice: Get Customer

Retrieves a customer from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-customer/run', {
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
| `customerId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cellphone": "string",
      "city": "string",
      "country": "string",
      "createtimeUtc": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "href": "string",
      "id": "string",
      "lastname": "Chen",
      "modifiedtimeUtc": "string",
      "organization": "string",
      "requestTime": 1,
      "state": "string",
      "street": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cellphone` | string | Cell phone number. |
| `city` | string | City. |
| `country` | string | Country. |
| `createtimeUtc` | string | Created timestamp in UTC. |
| `email` | string | Email address. |
| `firstname` | string | Customer first name. |
| `href` | string | API resource URL. |
| `id` | string | Customer ID. |
| `lastname` | string | Customer last name. |
| `modifiedtimeUtc` | string | Modified timestamp in UTC. |
| `organization` | string | Organization name. |
| `requestTime` | number | Provider request timestamp. |
| `state` | string | State or region. |
| `street` | string | Street address. |
| `zip` | string | Postal code. |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /customers/:customerId` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

