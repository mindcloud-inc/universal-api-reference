# Pipedream Utils: Formatting - [Text] Extract by Regular Expressions List (Regex)

Extracts matches from multiple regex patterns in Pipedream Utils.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/extract-by-regular-expressions-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/extract-by-regular-expressions-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key_0": "string",
    "input_0": "string",
    "regex_0": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/extract-by-regular-expressions-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key_0": "string",
      "input_0": "string",
      "regex_0": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key_0` | string | yes | The key where the extraction result for a regex will be stored |
| `input_0` | string | yes | The text you would like to find a pattern from |
| `regex_0` | string | yes | [Regular expression](https://www.w3schools.com/js/js_regexp.asp) |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pipedream Utils API returns.

## Native endpoint

Through the native Pipedream Utils API, this operation is `GET` (base URL `https://pipedream.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-by-regular-expressions-list.md) for the provider-specific parameters and requirements.

