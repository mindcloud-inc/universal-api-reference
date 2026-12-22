# Pipedream Utils: Formatting - [Numbers] Format Number

Formats a number without rounding in Pipedream Utils.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string",
    "toFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string",
      "toFormat": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | Number string you would like to format. |
| `inputDecimalMark` | string | no | The character the input uses to denote the decimal/fractional portion of the number. Defaults to period `.` |
| `toFormat` | string | yes | The format the number will be converted to. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pipedream Utils API returns.

## Native endpoint

Through the native Pipedream Utils API, this operation is `GET` (base URL `https://pipedream.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/format-number.md) for the provider-specific parameters and requirements.

