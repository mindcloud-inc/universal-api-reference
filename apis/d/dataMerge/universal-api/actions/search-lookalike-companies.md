# DataMerge: Search Lookalike Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-lookalike-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataMerge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-lookalike-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/search-lookalike-companies/run', {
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
| `companiesFilters` | object | no |  |
| `size` | number | no | Default: `5`. |
| `list` | string | no |  |
| `excludeAll` | boolean | no | Default: `false`. |
| `refresh` | boolean | no | Default: `false`. |
| `searchAfter` | string | no |  |
| `webhook` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DataMerge API returns.

## Native endpoint

Through the native DataMerge API, this operation is `POST /v1/company/lookalike` (base URL `https://api.datamerge.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-lookalike-companies.md) for the provider-specific parameters and requirements.

