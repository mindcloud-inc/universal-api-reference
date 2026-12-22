# MerrenIO: Configure Repeat Response Rule



```
POST https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/configure-repeat-response-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MerrenIO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/configure-repeat-response-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string",
    "isRecurring": true,
    "repeatType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/configure-repeat-response-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "string",
      "isRecurring": true,
      "repeatType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | Survey to configure. |
| `isRecurring` | boolean | yes | Whether repeat responses are enabled. |
| `repeatType` | string | yes | Recurring rule type, such as daily or weekly. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MerrenIO API returns.

## Native endpoint

Through the native MerrenIO API, this operation is `POST /survey/saveRecurringSurveyDetails` (base URL `https://app.merren.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/configure-repeat-response-rule.md) for the provider-specific parameters and requirements.

