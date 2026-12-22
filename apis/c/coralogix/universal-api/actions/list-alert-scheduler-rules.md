# Coralogix: List Alert Scheduler Rules



```
POST https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-alert-scheduler-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coralogix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-alert-scheduler-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-alert-scheduler-rules/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activeTimeframe` | string | no | Optional active_timeframe query parameter supported by the Coralogix OpenAPI endpoint. |
| `enabled` | boolean | no | Optional enabled query parameter supported by the Coralogix OpenAPI endpoint. |
| `alertSchedulerRulesIds` | string | no | Optional alert_scheduler_rules_ids query parameter supported by the Coralogix OpenAPI endpoint. |
| `nextPageToken` | string | no | Optional next_page_token query parameter supported by the Coralogix OpenAPI endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alertSchedulerRules": [
        {}
      ],
      "nextPageToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alertSchedulerRules` | array<object> | alertSchedulerRules returned by Coralogix. |
| `nextPageToken` | string | nextPageToken returned by Coralogix. |

## Native endpoint

Through the native Coralogix API, this operation is `GET /v1/alert-scheduler-rules/bulk` (base URL `https://api.eu2.coralogix.com/mgmt/openapi/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alert-scheduler-rules.md) for the provider-specific parameters and requirements.

