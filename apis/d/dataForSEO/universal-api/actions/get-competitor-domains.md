# DataForSEO: Get Competitor Domains

Retrieves competitor domain data from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-competitor-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-competitor-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-competitor-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Domain to analyze for competing domains. |
| `location_name` | string | no | Location context for the DataForSEO Labs analysis. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_code` | string | no | Language code for the analysis context. |
| `ignore_synonyms` | boolean | no | Exclude synonymous keywords from the comparison. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgPosition": 1,
      "competitorMetrics": {},
      "domain": "string",
      "fullDomainMetrics": {},
      "intersections": 1,
      "metrics": {},
      "seType": "string",
      "sumPosition": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgPosition` | number | Average ranking position across intersecting keywords. |
| `competitorMetrics` | object | Comparative metrics describing overlap with the target domain. |
| `domain` | string | Competing domain returned for the requested target. |
| `fullDomainMetrics` | object | Aggregated metrics for the full competing domain. |
| `intersections` | number | Count of shared ranking keywords between the target and competitor. |
| `metrics` | object | Keyword and traffic metrics for the competing domain. |
| `seType` | string | Search engine type for the competitor-domain record. |
| `sumPosition` | number | Summed ranking position across intersecting keywords. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/dataforseo_labs/google/competitors_domain/live.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-competitor-domains.md) for the provider-specific parameters and requirements.

