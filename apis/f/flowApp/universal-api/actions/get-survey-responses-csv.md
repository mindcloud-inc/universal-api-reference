# Flow App: Get Survey Responses CSV



```
POST https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-survey-responses-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-survey-responses-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionToken": "string",
    "surveyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/get-survey-responses-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionToken": "string",
      "surveyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionToken` | string | yes | The event session token for the survey responses CSV report. |
| `surveyId` | string | yes | The survey ID returned by the surveys endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | CSV report content returned by Flow. |

## Native endpoint

Through the native Flow App API, this operation is `GET /reports/events/sessions/csv/surveyDetail/:sessionToken/:surveyId` (base URL `https://prod.flowapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-responses-csv.md) for the provider-specific parameters and requirements.

