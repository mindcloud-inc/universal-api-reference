# DataForSEO: Get Bulk Traffic Estimation

Retrieves bulk traffic estimates from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-traffic-estimation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-traffic-estimation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targets[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-traffic-estimation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targets[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `targets[]` | array<string> | yes | Domains or URLs to estimate traffic for in bulk. |
| `location_name` | string | no | Location context for the DataForSEO Labs analysis. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_code` | string | no | Language code for the analysis context. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metrics": {},
      "target": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metrics` | object | Estimated keyword and traffic metrics for the target. |
| `target` | string | Target domain evaluated for traffic estimation. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/dataforseo_labs/bulk_traffic_estimation/live.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-traffic-estimation.md) for the provider-specific parameters and requirements.

