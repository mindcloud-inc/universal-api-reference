# Vadivelu HTTP codes: Get JPG Status Code Image



```
POST https://connect.mindcloud.co/v2/universal/apps/vadiveluHTTPCodes/actions/get-jpg-status-code-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vadivelu HTTP codes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadiveluHTTPCodes/actions/get-jpg-status-code-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statusCode": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadiveluHTTPCodes/actions/get-jpg-status-code-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "statusCode": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `statusCode` | list | yes | One status code with a first-party-documented JPG asset. One of: `0`, `1`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `2`, `20`, `21`, `22`, `23`, `24`, `25`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vadivelu HTTP codes API returns.

## Native endpoint

Through the native Vadivelu HTTP codes API, this operation is `GET /jpg/:statusCode` (base URL `https://vadivelu.anoram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-jpg-status-code-image.md) for the provider-specific parameters and requirements.

