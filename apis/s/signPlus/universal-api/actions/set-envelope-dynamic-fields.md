# Sign.Plus: Set Envelope Dynamic Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/set-envelope-dynamic-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sign.Plus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/set-envelope-dynamic-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "envelopeId": "string",
    "dynamicFields[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/set-envelope-dynamic-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "envelopeId": "string",
      "dynamicFields[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `envelopeId` | string | yes |  |
| `dynamicFields[]` | array<object> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sign.Plus API returns.

## Native endpoint

Through the native Sign.Plus API, this operation is `PUT /envelope/:envelope_id/dynamic_fields` (base URL `https://restapi.sign.plus/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-envelope-dynamic-fields.md) for the provider-specific parameters and requirements.

