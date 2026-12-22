# GrowthBook: Update a single fact metric

Updates an existing fact metric in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-fact-metric/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-fact-metric/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prj_19g6smo332up7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-fact-metric/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prj_19g6smo332up7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The id of the requested resource Default: `prj_19g6smo332up7`. |
| `name` | string | no |  |
| `description` | string | no |  |
| `owner` | string | no | The userId or email address of the owner. If an email address is provided, it will be used to look up the userId of the matching organization member. If an ID is provided, it will be validated as existing in the organization. |
| `projects` | list<string> | no |  |
| `tags` | list<string> | no |  |
| `metricType` | string | no |  |
| `numerator` | object | no |  |
| `denominator` | object | no | Only when metricType is 'ratio' |
| `inverse` | boolean | no | Set to true for things like Bounce Rate, where you want the metric to decrease |
| `quantileSettings` | object | no | Controls the settings for quantile metrics (mandatory if metricType is "quantile") |
| `cappingSettings` | object | no | Controls how outliers are handled |
| `windowSettings` | object | no | Controls the conversion window for the metric |
| `priorSettings` | object | no | Controls the bayesian prior for the metric. If omitted, organization defaults will be used. |
| `regressionAdjustmentSettings` | object | no | Controls the regression adjustment (CUPED) settings for the metric |
| `riskThresholdSuccess` | number | no | No longer used. Threshold for Risk to be considered low enough, as a proportion (e.g. put 0.0025 for 0.25%). <br/> Must be a non-negative number and must not be higher than `riskThresholdDanger`. |
| `riskThresholdDanger` | number | no | No longer used. Threshold for Risk to be considered too high, as a proportion (e.g. put 0.0125 for 1.25%). <br/> Must be a non-negative number. |
| `displayAsPercentage` | boolean | no | If true and the metric is a ratio or dailyParticipation metric, variation means will be displayed as a percentage. Defaults to true for dailyParticipation metrics and false for ratio metrics. |
| `minPercentChange` | number | no | Minimum percent change to consider uplift significant, as a proportion (e.g. put 0.005 for 0.5%) |
| `maxPercentChange` | number | no | Maximum percent change to consider uplift significant, as a proportion (e.g. put 0.5 for 50%) |
| `minSampleSize` | number | no |  |
| `targetMDE` | number | no |  |
| `managedBy` | string | no | Set this to "api" to disable editing in the GrowthBook UI |
| `archived` | boolean | no |  |
| `metricAutoSlices` | list<string> | no | Array of slice column names that will be automatically included in metric analysis. This is an enterprise feature. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "factMetric": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `factMetric` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `POST /fact-metrics/:id` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-fact-metric.md) for the provider-specific parameters and requirements.

