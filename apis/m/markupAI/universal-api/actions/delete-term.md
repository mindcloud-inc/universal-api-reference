# Markup AI: Delete Term

Deletes an existing term from Markup AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/markupAI/actions/delete-term/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Markup AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/markupAI/actions/delete-term/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "termSetId": "string",
    "termId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/markupAI/actions/delete-term/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "termSetId": "string",
      "termId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `termSetId` | string | yes | UUID of the parent term set. |
| `termId` | string | yes | UUID of the term to delete. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Markup AI API returns.

## Native endpoint

Through the native Markup AI API, this operation is `DELETE /v1/terminology/term-sets/:term_set_id/terms/:term_id` (base URL `https://api.markup.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-term.md) for the provider-specific parameters and requirements.

