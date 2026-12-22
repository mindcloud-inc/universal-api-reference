# Power Assist: Replace Text With Regex

Replaces text by regex in Power Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/replace-text-with-regex/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Power Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/replace-text-with-regex/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceString": "string",
    "pattern": "string",
    "replaceValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/replace-text-with-regex/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceString": "string",
      "pattern": "string",
      "replaceValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceString` | string | yes | The string to search within. |
| `pattern` | string | yes | Regex pattern with leading and trailing slash, optionally followed by flags, for example /\\d+/gi. |
| `replaceValue` | string | yes | Replacement value to insert for each match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result` | string | Regex replacement result. |

## Native endpoint

Through the native Power Assist API, this operation is `POST /api/string/regexReplace` (base URL `https://power-assist.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-text-with-regex.md) for the provider-specific parameters and requirements.

