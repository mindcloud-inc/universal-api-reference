# Quickbase: Run a Formula

Evaluates a Quickbase formula and returns the result.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-formula/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-formula/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "formula": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/run-a-formula/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "formula": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The Quickbase table identifier. |
| `formula` | string | yes | The Quickbase formula to run. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rid` | number | no | Optional record ID for formulas that require record context. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string | The formula result returned by Quickbase. |

## Native endpoint

Through the native Quickbase API, this operation is `POST v1/formula/run` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-a-formula.md) for the provider-specific parameters and requirements.

