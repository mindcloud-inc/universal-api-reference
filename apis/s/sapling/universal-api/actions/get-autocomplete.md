# Sapling: Get Autocomplete

Retrieves autocomplete suggestions for text from Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-autocomplete/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-autocomplete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-autocomplete/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Text that should be autocompleted. |
| `sessionId` | string | no | Document or session identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hash": "string",
      "output": "string",
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hash` | string |  |
| `output` | string |  |
| `query` | string |  |

## Native endpoint

Through the native Sapling API, this operation is `POST /api/v1/complete` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-autocomplete.md) for the provider-specific parameters and requirements.

