# MerrenIO: View Individual Table And Pie Chart Responses



```
POST https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/view-individual-table-and-pie-chart-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MerrenIO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/view-individual-table-and-pie-chart-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "680000000000000000000000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/view-individual-table-and-pie-chart-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "680000000000000000000000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | Survey identifier to summarize. Example: `680000000000000000000000`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MerrenIO API returns.

## Native endpoint

Through the native MerrenIO API, this operation is `GET /survey/getQuestionSummary/:surveyId` (base URL `https://app.merren.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-individual-table-and-pie-chart-responses.md) for the provider-specific parameters and requirements.

