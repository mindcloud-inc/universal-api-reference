# DataForSEO: Get Domain Rank Overview

Retrieves domain rank overview data from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-domain-rank-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-domain-rank-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-domain-rank-overview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Domain to analyze for rank overview. |
| `location_name` | string | no | Location context for the DataForSEO Labs analysis. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_code` | string | no | Language code for the analysis context. |
| `ignore_synonyms` | boolean | no | Exclude synonymous keywords from the overview. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "languageCode": "string",
      "locationCode": 1,
      "metrics": {},
      "seType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `languageCode` | string | Provider language code used for the overview. |
| `locationCode` | number | Provider location code used for the overview. |
| `metrics` | object | Aggregated ranking metrics for the requested domain. |
| `seType` | string | Search engine type for the domain overview record. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/dataforseo_labs/google/domain_rank_overview/live.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-rank-overview.md) for the provider-specific parameters and requirements.

