# Verificaremails: Validate Single Phone Syntactic Input

Retrieves a phone syntactic validation result from Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-phone-syntactic-input/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-phone-syntactic-input/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "34934511100"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-phone-syntactic-input/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "34934511100"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | Phone number with international prefix. Example: 34934511100. Example: `34934511100`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verificaremails API returns.

## Native endpoint

Through the native Verificaremails API, this operation is `GET /phonesyntactic/validate/single` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-single-phone-syntactic-input.md) for the provider-specific parameters and requirements.

