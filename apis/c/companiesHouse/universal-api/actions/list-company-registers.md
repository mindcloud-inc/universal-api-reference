# Companies House: List Company Registers

Retrieves company registers from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-registers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-registers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-company-registers/run', {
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
      "company_number": "string",
      "etag": "string",
      "kind": "string",
      "links": {},
      "registers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_number` | string |  |
| `etag` | string |  |
| `kind` | string |  |
| `links` | object |  |
| `registers` | array |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/registers` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-registers.md) for the provider-specific parameters and requirements.

