# InflatableOffice: List Detailed Customers

Retrieves customers with detailed fields from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-customers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-customers/run', {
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
      "fromCustomerProvider": true,
      "href": "string",
      "id": "string",
      "lastname": "Chen",
      "modifiedtimeUtc": "string",
      "organization": "string",
      "requestTime": 1,
      "state": "string",
      "street": "string",
      "tags": [
        "string"
      ],
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cellphone` | string |  |
| `city` | string |  |
| `country` | string |  |
| `createtimeUtc` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `fromCustomerProvider` | boolean |  |
| `href` | string |  |
| `id` | string |  |
| `lastname` | string |  |
| `modifiedtimeUtc` | string |  |
| `organization` | string |  |
| `requestTime` | number |  |
| `state` | string |  |
| `street` | string |  |
| `tags` | array<string> |  |
| `zip` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /customers` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-detailed-customers.md) for the provider-specific parameters and requirements.

