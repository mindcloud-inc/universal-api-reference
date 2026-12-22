# Insult API: Get Insult JSON



```
POST https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-insult-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Insult API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-insult-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-insult-json/run', {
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
| `lang` | string | no |  |
| `plural` | string | no |  |
| `template` | string | no |  |
| `who` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "args": {},
      "error": true,
      "error_message": "string",
      "insult": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `args` | object |  |
| `error` | boolean |  |
| `error_message` | string |  |
| `insult` | string |  |

## Native endpoint

Through the native Insult API API, this operation is `GET /insult.json` (base URL `https://insult.mattbas.org/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-insult-json.md) for the provider-specific parameters and requirements.

