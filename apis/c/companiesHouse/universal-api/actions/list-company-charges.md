# Companies House: List Company Charges

Retrieves company charges from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-charges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-charges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-charges/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "etag": "string",
      "items": [
        "string"
      ],
      "part_satisfied_count": 1,
      "satisfied_count": 1,
      "total_count": 1,
      "unfiltered_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `etag` | string |  |
| `items` | array |  |
| `part_satisfied_count` | number |  |
| `satisfied_count` | number |  |
| `total_count` | number |  |
| `unfiltered_count` | number |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/charges` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-charges.md) for the provider-specific parameters and requirements.

