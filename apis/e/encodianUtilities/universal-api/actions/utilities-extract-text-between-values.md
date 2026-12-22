# Encodian - Utilities: Utilities - Extract Text between Values



```
POST https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-text-between-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Utilities `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-text-between-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-text-between-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text from which a value is to be extracted |
| `startValue` | string | no | The text value to start the extraction from |
| `endValue` | string | no | The text value to end the extraction from |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ignoreCase` | boolean | no | Set whether the text case should be ignored when executing the extraction Default: `true`. |
| `includeValues` | string | no | Set whether any or both of the 'Start Value' and 'End Value' should be included within the result One of: `0`, `1`, `2`, `3`. Default: `None`. |
| `trimResult` | boolean | no | Set whether white-space should be trimmed from the extracted string Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        "string"
      ],
      "httpStatusCode": 1,
      "httpStatusMessage": "string",
      "operationId": "string",
      "operationStatus": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> |  |
| `httpStatusCode` | number |  |
| `httpStatusMessage` | string |  |
| `operationId` | string |  |
| `operationStatus` | string |  |
| `result` | string | The response value for the request |

## Native endpoint

Through the native Encodian - Utilities API, this operation is `POST /api/v1/Utilities/ExtractTextBetweenValues` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/utilities-extract-text-between-values.md) for the provider-specific parameters and requirements.

