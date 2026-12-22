# Companies House: List Company PSC Statements

Retrieves company persons with significant control statements from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-psc-statements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-psc-statements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "string",
    "itemsPerPage": "string",
    "registerView": "string",
    "startIndex": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-psc-statements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "string",
      "itemsPerPage": "string",
      "registerView": "string",
      "startIndex": "string"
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
| `itemsPerPage` | string | yes | The number of PSC statements to return per page. |
| `registerView` | string | yes | Whether to return the register view of the PSC statement data. |
| `startIndex` | string | yes | The zero-based index of the first PSC statement to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_count": 1,
      "ceased_count": 1,
      "items": [
        "string"
      ],
      "items_per_page": 1,
      "links": {},
      "start_index": 1,
      "total_results": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_count` | number |  |
| `ceased_count` | number |  |
| `items` | array |  |
| `items_per_page` | number |  |
| `links` | object |  |
| `start_index` | number |  |
| `total_results` | number |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/persons-with-significant-control-statements` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-psc-statements.md) for the provider-specific parameters and requirements.

