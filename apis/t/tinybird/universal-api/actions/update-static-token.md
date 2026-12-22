# Tinybird: Update Static Token



```
POST https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-static-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tinybird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-static-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "token": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-static-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "token": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Optional Markdown description. |
| `name` | string | no | Optional new static token name. |
| `scope` | string | no | Optional replacement scope. |
| `token` | string | yes | The static token name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "name": "Ava Chen",
      "scopes": [
        {}
      ],
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `name` | string |  |
| `scopes` | array<object> |  |
| `token` | string | Static token value; handle as sensitive output. |

## Native endpoint

Through the native Tinybird API, this operation is `PUT v0/tokens/:token` (base URL `{{credentials.apiHost}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-static-token.md) for the provider-specific parameters and requirements.

