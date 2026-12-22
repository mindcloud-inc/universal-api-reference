# Shadify: Verify Sudoku String

Retrieves a Sudoku validation result from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-string/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-string/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task": "123456789-456789123-789123456-234567891-567891234-891234567-345678912-678912345-912345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-string/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task": "123456789-456789123-789123456-234567891-567891234-891234567-345678912-678912345-912345678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task` | string | yes | Required Sudoku rows joined by dashes, such as 123-123-123. Default: `123456789-456789123-789123456-234567891-567891234-891234567-345678912-678912345-912345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true,
      "position": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean | Whether the Sudoku task is valid. |
| `position` | string | Error position, or an empty string when valid. |

## Native endpoint

Through the native Shadify API, this operation is `GET /sudoku/verifier` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-sudoku-string.md) for the provider-specific parameters and requirements.

