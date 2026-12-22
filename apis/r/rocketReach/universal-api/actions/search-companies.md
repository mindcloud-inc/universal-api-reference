# RocketReach: Search Companies

Finds companies in RocketReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RocketReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-companies/run', {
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
| `order_by` | string | no | Specifies the ordering of search results. Popularity matches the Search web app ordering. |
| `page_size` | number | no | Maximum number of results to return per page (1-100). |
| `query` | object | no | RocketReach CompanyQuery object. Pass any documented company-search filters here, including fields such as domain, name, industry, location, techstack, keyword, and other provider-supported nested keys. |
| `query.domain[]` | array<string> | no |  |
| `query.name[]` | array<string> | no |  |
| `start` | number | no | Start index of the request results, counting from 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companies": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies` | array<object> | Company search results. |
| `pagination` | object | Search pagination metadata returned by RocketReach. |

## Native endpoint

Through the native RocketReach API, this operation is `POST /searchCompany` (base URL `https://api.rocketreach.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

