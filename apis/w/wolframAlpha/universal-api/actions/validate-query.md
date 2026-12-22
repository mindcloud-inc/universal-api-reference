# Wolfram Alpha: Validate Query

Validates whether a Wolfram Alpha query can be processed.

```
POST https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/validate-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wolfram Alpha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/validate-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wolframAlpha/actions/validate-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | Natural-language query to validate before requesting full results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "query": "string",
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Validation message or diagnostics. |
| `query` | string | Original query text. |
| `valid` | boolean | Whether the query validated successfully. |

## Native endpoint

Through the native Wolfram Alpha API, this operation is `GET /v2/validatequery` (base URL `https://api.wolframalpha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-query.md) for the provider-specific parameters and requirements.

