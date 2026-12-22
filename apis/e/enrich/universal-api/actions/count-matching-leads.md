# Enrich.so: Count Matching Leads

Retrieves lead counts from Enrich.so by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/count-matching-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/count-matching-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/count-matching-leads/run', {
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
      "count": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of leads matching the filters. |
| `total` | number | Total matching lead count, when provided. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /lead-finder/count` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-matching-leads.md) for the provider-specific parameters and requirements.

