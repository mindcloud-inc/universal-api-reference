# Enrich.so: Search Leads

Finds leads in Enrich.so by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/search-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/search-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": {
      "company": {
        "domains": [
          "stripe.com"
        ]
      }
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/search-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": {"company":{"domains":["stripe.com"]}}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Lead finder filter object. Default: `{"company":{"domains":["stripe.com"]}}`. |
| `page` | number | no | Page number, starting at 1. |
| `pageSize` | number | no | Results per page. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `excludeFilters` | object | no | Optional filters to exclude. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "firstName": "Ava",
      "insights": {},
      "lastName": "Chen",
      "linkedin": "https://example.com",
      "location": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string | Lead company name. |
| `firstName` | string | Lead first name. |
| `insights` | object | Lead and company insights returned by search. |
| `lastName` | string | Lead last name, potentially masked by default search results. |
| `linkedin` | string | Lead LinkedIn profile URL. |
| `location` | string | Lead location. |
| `title` | string | Lead job title. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /lead-finder/search` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-leads.md) for the provider-specific parameters and requirements.

