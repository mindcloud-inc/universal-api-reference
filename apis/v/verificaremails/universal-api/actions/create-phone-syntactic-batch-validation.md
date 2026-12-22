# Verificaremails: Create Phone Syntactic Batch Validation

Creates a phone syntactic batch validation in Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/create-phone-syntactic-batch-validation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/create-phone-syntactic-batch-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string",
    "column": "A"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/create-phone-syntactic-batch-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string",
      "column": "A"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | CSV, XLS, XLSX, or TXT file containing the phone values for syntactic validation. |
| `column` | string | yes | Column letter or number containing the phone values. Example: `A`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sendEmail` | list | no | Send a completion email when processing finishes. One of: `No`, `Yes`. Default: `0`. |
| `callbackUrl` | string | no | Webhook URL to call after the batch completes. Example: `https://example.com/webhooks/verificaremails`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verificaremails API returns.

## Native endpoint

Through the native Verificaremails API, this operation is `POST /phonesyntactic/validate/multiple` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-phone-syntactic-batch-validation.md) for the provider-specific parameters and requirements.

