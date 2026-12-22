# Prospeo: Search Companies by Industry and Headcount

Finds companies in Prospeo by industry and headcount.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-industry-and-headcount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-industry-and-headcount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": {
      "company_industry": {
        "include": [
          "Software Development",
          "IT Services and IT Consulting"
        ]
      },
      "company_headcount_range": [
        "101-200",
        "201-500",
        "501-1000"
      ]
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-industry-and-headcount/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": {"company_industry":{"include":["Software Development","IT Services and IT Consulting"]},"company_headcount_range":["101-200","201-500","501-1000"]}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Company industry and headcount filters. Default: `{"company_industry":{"include":["Software Development","IT Services and IT Consulting"]},"company_headcount_range":["101-200","201-500","501-1000"]}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /search-company` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies-by-industry-and-headcount.md) for the provider-specific parameters and requirements.

