# Matomo: AbTesting update Experiment



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/ab-testing-update-experiment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/ab-testing-update-experiment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idExperiment": "string",
    "idSite": "1",
    "name": "Ava Chen",
    "description": "string",
    "hypothesis": "string",
    "variations": "string",
    "confidenceThreshold": "string",
    "mdeRelative": "string",
    "percentageParticipants": "string",
    "successMetrics": "string",
    "includedTargets": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/ab-testing-update-experiment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idExperiment": "string",
      "idSite": "1",
      "name": "Ava Chen",
      "description": "string",
      "hypothesis": "string",
      "variations": "string",
      "confidenceThreshold": "string",
      "mdeRelative": "string",
      "percentageParticipants": "string",
      "successMetrics": "string",
      "includedTargets": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idExperiment` | string | yes | Matomo API parameter. |
| `idSite` | number | yes | Matomo API parameter. Default: `1`. |
| `name` | string | yes | Matomo API parameter. |
| `description` | string | yes | Matomo API parameter. |
| `hypothesis` | string | yes | Matomo API parameter. |
| `variations` | string | yes | Matomo API parameter. |
| `confidenceThreshold` | string | yes | Matomo API parameter. |
| `mdeRelative` | string | yes | Matomo API parameter. |
| `percentageParticipants` | string | yes | Matomo API parameter. |
| `successMetrics` | string | yes | Matomo API parameter. |
| `includedTargets` | string | yes | Matomo API parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `excludedTargets` | string | no | Matomo API parameter. Default: `Array`. |
| `startDate` | string | no | Matomo API parameter. |
| `endDate` | string | no | Matomo API parameter. |
| `forwardUtmParams` | string | no | Matomo API parameter. |
| `forwardAllQueryParams` | string | no | Matomo API parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "nb_actions": 1,
      "nb_uniq_visitors": 1,
      "nb_visits": 1,
      "result": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string | Matomo response label |
| `nb_actions` | number | Actions |
| `nb_uniq_visitors` | number | Unique visitors |
| `nb_visits` | number | Visits |
| `result` | string | Operation result |
| `value` | string | Matomo response value |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ab-testing-update-experiment.md) for the provider-specific parameters and requirements.

