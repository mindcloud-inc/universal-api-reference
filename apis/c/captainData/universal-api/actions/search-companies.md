# Captain Data: Search Companies

Finds companies in Captain Data by Sales Navigator query.

```
POST https://connect.mindcloud.co/v2/universal/apps/captainData/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Captain Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captainData/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captainData/actions/search-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Sales Navigator company search query copied from the LinkedIn search URL. |
| `cursor` | string | no | Pagination cursor from the X-Pagination-Next response header. |
| `pageSize` | number | no | Captain Data fixed company-search page size. Leave at the documented default. Default: `25`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "company_name": "Ava Chen",
      "description": "string",
      "li_company_id": 1,
      "li_company_url": "https://example.com",
      "number_employees": "string",
      "sn_company_url": "https://example.com",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `company_name` | string |  |
| `description` | string |  |
| `li_company_id` | number |  |
| `li_company_url` | string |  |
| `number_employees` | string |  |
| `sn_company_url` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Captain Data API, this operation is `GET /companies/search` (base URL `https://api.captaindata.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

