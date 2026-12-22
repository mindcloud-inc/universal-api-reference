# ID Analyzer: Update the final transaction decision

Updates a saved transaction decision in ID Analyzer.

```
POST https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/update-the-final-transaction-decision/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ID Analyzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/update-the-final-transaction-decision/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "decision": "string",
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/update-the-final-transaction-decision/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "decision": "string",
      "transactionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `decision` | string | yes | Manual review decision. |
| `transactionId` | string | yes | Saved transaction ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ID Analyzer API returns.

## Native endpoint

Through the native ID Analyzer API, this operation is `PATCH /transaction/:transactionId` (base URL `https://api2.idanalyzer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-the-final-transaction-decision.md) for the provider-specific parameters and requirements.

