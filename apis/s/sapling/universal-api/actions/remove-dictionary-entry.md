# Sapling: Remove Dictionary Entry

Deletes a dictionary entry from Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/remove-dictionary-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/remove-dictionary-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dictionaryEntryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/remove-dictionary-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dictionaryEntryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dictionaryEntryId` | string | yes | UUID of the dictionary entry to remove. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sapling API returns.

## Native endpoint

Through the native Sapling API, this operation is `DELETE /api/v1/dictionary/:dictionaryEntryId` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-dictionary-entry.md) for the provider-specific parameters and requirements.

