# Société.com: Search Companies

Finds companies in Société.com by company name.

```
POST https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Société.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/search-companies/run', {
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
| `companyName` | string | no | Company name to search. |
| `limit` | string | no | Maximum results to return. |
| `start` | string | no | Result offset, starting at 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nbtot": 1,
      "page": 1,
      "results": [
        {}
      ],
      "totalpages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nbtot` | number | Total matching companies returned by the search. |
| `page` | number | Current result page returned by the search. |
| `results` | array<object> | Matching company records returned by the search. |
| `totalpages` | number | Total available result pages. |

## Native endpoint

Through the native Société.com API, this operation is `GET /entreprise/search` (base URL `https://api.societe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

