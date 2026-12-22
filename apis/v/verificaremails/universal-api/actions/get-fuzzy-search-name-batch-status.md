# Verificaremails: Get Fuzzy Search Name Batch Status

Retrieves a fuzzy search name batch validation status from Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-fuzzy-search-name-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-fuzzy-search-name-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "Provider request ID"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-fuzzy-search-name-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "Provider request ID"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Batch request ID returned when the fuzzy search name batch validation was created. Example: `Provider request ID`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verificaremails API returns.

## Native endpoint

Through the native Verificaremails API, this operation is `GET /fuzzysearch/status/{{requestId}}` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fuzzy-search-name-batch-status.md) for the provider-specific parameters and requirements.

