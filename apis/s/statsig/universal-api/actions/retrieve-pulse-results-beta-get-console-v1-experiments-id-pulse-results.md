# Statsig: Retrieve Pulse Results (Beta)

Retrieves pulse results from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-pulse-results-beta-get-console-v1-experiments-id-pulse-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-pulse-results-beta-get-console-v1-experiments-id-pulse-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "control": "string",
    "test": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-pulse-results-beta-get-console-v1-experiments-id-pulse-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "control": "string",
      "test": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | id |
| `control` | string | yes | Control Group ID |
| `test` | string | yes | Test Group ID |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cuped` | string | no | Whether to apply CUPED. Allowed values are "true" or "false". |
| `confidence` | string | no | Confidence interval (0-100) |
| `applyBonferroniPerVariant` | string | no | Whether to apply Bonferroni Per Variant. Allowed values are "true" or "false". |
| `applyBonferroniPerMetric` | string | no | Whether to apply Bonferroni Per Metric. Allowed values are "true" or "false". |
| `bonferroniPrimaryMetricWeight` | string | no | α allocated to primary metrics |
| `applyBenjaminiHochbergPerMetric` | string | no | Whether to apply Benjamini-Hochberg Correction Per Metric. Allowed values are "true" or "false". |
| `applyBenjaminiHochbergPerVariant` | string | no | Whether to apply Benjamini-Hochberg Correction Per Variant. Allowed values are "true" or "false". |
| `date` | string | no | Date for pulse results. format must be YYYY-MM-DD |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/experiments/{id}/pulse_results` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-pulse-results-beta-get-console-v1-experiments-id-pulse-results.md) for the provider-specific parameters and requirements.

