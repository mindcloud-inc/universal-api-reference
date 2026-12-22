# ClinicalTrials.gov: Get Field Value Statistics



```
POST https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-field-value-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClinicalTrials.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-field-value-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-field-value-statistics/run', {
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
| `fields` | string | no | One or more data fields or pieces to analyze. |
| `types` | string | no | Optional field types to restrict the statistics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field": "string",
      "missingStudiesCount": 1,
      "piece": "string",
      "topValues": [
        {}
      ],
      "type": "string",
      "uniqueValuesCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field` | string | JSON field path analyzed. |
| `missingStudiesCount` | number | Number of studies missing the requested field. |
| `piece` | string | ClinicalTrials.gov piece name analyzed. |
| `topValues` | array<object> | Most common observed values. |
| `type` | string | Statistic type for the requested field. |
| `uniqueValuesCount` | number | Number of distinct values found. |

## Native endpoint

Through the native ClinicalTrials.gov API, this operation is `GET /stats/field/values` (base URL `https://clinicaltrials.gov/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-field-value-statistics.md) for the provider-specific parameters and requirements.

