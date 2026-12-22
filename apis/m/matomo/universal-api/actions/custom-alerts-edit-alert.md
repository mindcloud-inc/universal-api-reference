# Matomo: CustomAlerts edit Alert



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-alerts-edit-alert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-alerts-edit-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idAlert": "string",
    "name": "Ava Chen",
    "idSites": "1",
    "period": "day",
    "emailMe": "ava@example.com",
    "additionalEmails": "ava@example.com",
    "phoneNumbers": "string",
    "metric": "string",
    "metricCondition": "string",
    "metricValue": "string",
    "comparedTo": "string",
    "reportUniqueId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-alerts-edit-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idAlert": "string",
      "name": "Ava Chen",
      "idSites": "1",
      "period": "day",
      "emailMe": "ava@example.com",
      "additionalEmails": "ava@example.com",
      "phoneNumbers": "string",
      "metric": "string",
      "metricCondition": "string",
      "metricValue": "string",
      "comparedTo": "string",
      "reportUniqueId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idAlert` | string | yes | Matomo API parameter. |
| `name` | string | yes | Matomo API parameter. |
| `idSites` | string | yes | Matomo API parameter. Default: `1`. |
| `period` | string | yes | Matomo API parameter. Default: `day`. |
| `emailMe` | string | yes | Matomo API parameter. |
| `additionalEmails` | string | yes | Matomo API parameter. |
| `phoneNumbers` | string | yes | Matomo API parameter. |
| `metric` | string | yes | Matomo API parameter. |
| `metricCondition` | string | yes | Matomo API parameter. |
| `metricValue` | string | yes | Matomo API parameter. |
| `comparedTo` | string | yes | Matomo API parameter. |
| `reportUniqueId` | string | yes | Matomo API parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reportCondition` | string | no | Matomo API parameter. |
| `reportValue` | string | no | Matomo API parameter. |
| `reportMediums` | string | no | Matomo API parameter. Default: `Array`. |
| `slackChannelID` | string | no | Matomo API parameter. |
| `msTeamsWebhookUrl` | string | no | Matomo API parameter. |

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

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/custom-alerts-edit-alert.md) for the provider-specific parameters and requirements.

