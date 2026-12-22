# Intruder: List Occurrence Scanner Output



```
POST https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-occurrence-scanner-output/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intruder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-occurrence-scanner-output/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "issueId": "string",
    "occurrenceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-occurrence-scanner-output/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "issueId": "string",
      "occurrenceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `issueId` | string | yes | The Intruder issue identifier. |
| `occurrenceId` | string | yes | The Intruder issue occurrence identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "plugin": {},
      "scannerOutput": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `plugin` | object |  |
| `scannerOutput` | array |  |

## Native endpoint

Through the native Intruder API, this operation is `GET /issues/:issue_id/occurrences/:occurrence_id/scanner_output/` (base URL `https://api.intruder.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-occurrence-scanner-output.md) for the provider-specific parameters and requirements.

