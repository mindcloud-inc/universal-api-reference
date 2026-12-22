# Verificaremails: Validate Single Fuzzy Search Name Input

Retrieves a fuzzy search name validation result from Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-fuzzy-search-name-input/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-fuzzy-search-name-input/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "Use a JSON string like {\"name\":\"Name\",\"use_first_names\":1,\"gender\":\"M\",\"country\":\"ES\"}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/validate-single-fuzzy-search-name-input/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "Use a JSON string like {\"name\":\"Name\",\"use_first_names\":1,\"gender\":\"M\",\"country\":\"ES\"}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | JSON object encoded as a string. Example: {"name":"Name","use_first_names":1,"gender":"M","country":"ES"}. Example: `Use a JSON string like {"name":"Name","use_first_names":1,"gender":"M","country":"ES"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verificaremails API returns.

## Native endpoint

Through the native Verificaremails API, this operation is `GET /fuzzysearch/validate/single` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-single-fuzzy-search-name-input.md) for the provider-specific parameters and requirements.

