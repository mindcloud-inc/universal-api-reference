# Evil Insult: Generate Insult (Text)



```
POST https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evil Insult `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | list | no | Language for the intentionally insulting/offensive provider output. Defaults to English when omitted. One of: `cn`, `de`, `el`, `en`, `es`, `fr`, `ru`, `sw`. Default: `en`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Evil Insult API returns.

## Native endpoint

Through the native Evil Insult API, this operation is `GET /generate_insult.php` (base URL `https://evilinsult.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-insult-text.md) for the provider-specific parameters and requirements.

