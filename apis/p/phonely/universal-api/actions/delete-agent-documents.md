# Phonely: Delete Agent Documents

Deletes agent documents from Phonely.

```
POST https://connect.mindcloud.co/v2/universal/apps/phonely/actions/delete-agent-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phonely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phonely/actions/delete-agent-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "W4LT4yDethRPfyCn9YAEVeIqrDf1",
    "agentId": "nlBwoRo2blPKAKB29rQZ",
    "documentId": "document-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phonely/actions/delete-agent-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "W4LT4yDethRPfyCn9YAEVeIqrDf1",
      "agentId": "nlBwoRo2blPKAKB29rQZ",
      "documentId": "document-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Your Phonely user ID. Example: `W4LT4yDethRPfyCn9YAEVeIqrDf1`. |
| `agentId` | string | yes | The ID of the agent that owns the document. Example: `nlBwoRo2blPKAKB29rQZ`. |
| `documentId` | string | yes | The ID of the knowledge-base document to delete. Example: `document-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Phonely API, this operation is `DELETE /api/agent-documents` (base URL `https://app.phonely.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-agent-documents.md) for the provider-specific parameters and requirements.

