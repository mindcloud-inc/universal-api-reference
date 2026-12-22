# Galileo: Get Experiment Metric Settings

Retrieves metric settings for a Galileo experiment.

```
POST https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metric-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Galileo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metric-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experimentId": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metric-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experimentId": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experimentId` | string | yes | Galileo experiment UUID. |
| `projectId` | string | yes | Galileo project UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "scorers": [
        {
          "cotEnabled": true,
          "filters": [
            {
              "caseSensitive": true,
              "name": "Ava Chen",
              "operator": "string",
              "value": "string"
            }
          ],
          "id": "string",
          "inputType": "string",
          "modelName": "Ava Chen",
          "modelType": "string",
          "multimodalCapabilities": [
            "string"
          ],
          "name": "Ava Chen",
          "numJudges": 1,
          "outputType": "string",
          "rollUpMethod": "string",
          "scoreableNodeTypes": [
            "string"
          ],
          "scorerType": "string",
          "scorerVersion": {},
          "scoreType": "string"
        }
      ],
      "segmentFilters": [
        {
          "filter": {},
          "llmScorers": true,
          "sampleRate": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scorers` | array<object> |  |
| `scorers[].cotEnabled` | boolean |  |
| `scorers[].filters` | array<object> |  |
| `scorers[].filters[].caseSensitive` | boolean |  |
| `scorers[].filters[].name` | string |  |
| `scorers[].filters[].operator` | string |  |
| `scorers[].filters[].value` | string |  |
| `scorers[].id` | string |  |
| `scorers[].inputType` | string |  |
| `scorers[].modelName` | string |  |
| `scorers[].modelType` | string |  |
| `scorers[].multimodalCapabilities` | array<string> |  |
| `scorers[].name` | string |  |
| `scorers[].numJudges` | number |  |
| `scorers[].outputType` | string |  |
| `scorers[].rollUpMethod` | string |  |
| `scorers[].scoreableNodeTypes` | array<string> |  |
| `scorers[].scorerType` | string |  |
| `scorers[].scorerVersion` | object |  |
| `scorers[].scoreType` | string |  |
| `segmentFilters` | array<object> |  |
| `segmentFilters[].filter` | object |  |
| `segmentFilters[].llmScorers` | boolean |  |
| `segmentFilters[].sampleRate` | number |  |

## Native endpoint

Through the native Galileo API, this operation is `GET /v2/projects/:project_id/experiments/:experiment_id/metric_settings` (base URL `https://api.galileo.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-experiment-metric-settings.md) for the provider-specific parameters and requirements.

