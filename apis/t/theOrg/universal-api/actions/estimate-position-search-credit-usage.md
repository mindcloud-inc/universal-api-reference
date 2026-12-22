# The Org: Estimate Position Search Credit Usage

Estimates position search credit usage in The Org.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/estimate-position-search-credit-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Org `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/estimate-position-search-credit-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "limit": "1",
    "offset": "0",
    "filters": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/estimate-position-search-credit-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "limit": "1",
      "offset": "0",
      "filters": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | yes | Maximum number of results to return, up to 1000. Default: `1`. |
| `offset` | number | yes | Result offset, up to 10000. Default: `0`. |
| `filters` | object | yes | Search filters object matching the official Position API contract. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "creditCost": 1,
        "remainingCredits": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.creditCost` | number | Estimated credits required for the supplied position search |
| `data.remainingCredits` | number | Remaining credits after applying the estimate |

## Native endpoint

Through the native The Org API, this operation is `POST /v1.1/positions/credit-usage` (base URL `https://api.theorg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/estimate-position-search-credit-usage.md) for the provider-specific parameters and requirements.

