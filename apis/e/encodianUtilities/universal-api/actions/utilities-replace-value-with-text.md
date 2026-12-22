# Encodian - Utilities: Utilities - Replace Value with Text



```
POST https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-replace-value-with-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Utilities `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-replace-value-with-text/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-replace-value-with-text/run', {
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
| `text` | string | yes | The text value to process |
| `searchText` | string | no | The text to locate and replace with the 'Replacement Text' value, a blank value is treated as white-space |
| `replacementText` | string | no | The text to replace the matched values with, a blank value will remove the matched text values |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trimResult` | boolean | no | Set whether white-space should be trimmed from the processed text value Default: `true`. |
| `ignoreCase` | boolean | no | Set whether text case should be ignored when searching the text value Default: `false`. |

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

Through the native Encodian - Utilities API, this operation is `POST /api/v1/Utilities/ReplaceValueWithText` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/utilities-replace-value-with-text.md) for the provider-specific parameters and requirements.

