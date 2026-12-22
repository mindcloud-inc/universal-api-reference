# Eagle Doc: Submit Corrected Extraction Feedback

Creates corrected extraction feedback in Eagle Doc.

```
POST https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/submit-corrected-extraction-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eagle Doc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/submit-corrected-extraction-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "corrected": "string",
    "file": "string",
    "original": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/submit-corrected-extraction-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "corrected": "string",
      "file": "string",
      "original": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `corrected` | file | yes | Corrected extraction JSON file |
| `file` | file | yes | Original document file used for extraction |
| `original` | file | yes | Original extraction JSON file |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Eagle Doc API returns.

## Native endpoint

Through the native Eagle Doc API, this operation is `POST /api/docu/learning` (base URL `https://de.eagle-doc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-corrected-extraction-feedback.md) for the provider-specific parameters and requirements.

