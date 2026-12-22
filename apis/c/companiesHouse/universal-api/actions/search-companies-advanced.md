# Companies House: Search Companies Advanced

Finds companies in Companies House by advanced filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-companies-advanced/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-companies-advanced/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/search-companies-advanced/run', {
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
| `companyNameIncludes` | string | no | Filter results to company names containing this text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "etag": "string",
      "hits": 1,
      "items": [
        "string"
      ],
      "kind": "string",
      "top_hit": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `etag` | string |  |
| `hits` | number |  |
| `items` | array |  |
| `kind` | string |  |
| `top_hit` | object |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /advanced-search/companies` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies-advanced.md) for the provider-specific parameters and requirements.

