# SuperMCP: Get Campaign Resources



```
POST https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-campaign-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperMCP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-campaign-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataSourceId": "string",
    "accountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-campaign-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataSourceId": "string",
      "accountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataSourceId` | string | yes | Ad platform data source code: AW, FA, AC, TIK, or LIA. |
| `accountId` | string | yes | Platform ad account ID from Discover Accounts. |
| `resourceType` | string | no | Resource to query: campaigns, health_check, assets, pages, posts, keyword_ideas, keyword_volumes, targeting_search, reach_estimate, audiences, recommendations, history, or conversions. Default: `campaigns`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params` | object | no | Resource-type-specific parameters as documented by Supermetrics. |
| `maxRows` | number | no | Maximum resources to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "notes": [
        "string"
      ],
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `notes` | array<string> | Provider notes. |
| `results` | array<object> | Campaign or resource results. |

## Native endpoint

Through the native SuperMCP API, this operation is `POST /mcp/campaign_and_resource_get` (base URL `https://mcp.supermetrics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-resources.md) for the provider-specific parameters and requirements.

