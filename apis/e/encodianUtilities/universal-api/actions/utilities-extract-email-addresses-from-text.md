# Encodian - Utilities: Utilities - Extract Email Addresses from Text



```
POST https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-email-addresses-from-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Utilities `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-email-addresses-from-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "regex": "\\S+?@\\S+?\\.\\S+"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-extract-email-addresses-from-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "regex": "\\S+?@\\S+?\\.\\S+"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text from which email addresses are to be extracted |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `regex` | string | yes | The default regular expression used for extraction Default: `\\S+?@\\S+?\\.\\S+`. |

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
      "result": [
        "string"
      ]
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
| `result` | array<string> | The response value for the request |

## Native endpoint

Through the native Encodian - Utilities API, this operation is `POST /api/v1/Utilities/ExtractEmailAddressesFromText` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/utilities-extract-email-addresses-from-text.md) for the provider-specific parameters and requirements.

