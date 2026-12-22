# Apideck: Authorize

Starts an OAuth authorization flow in Apideck Vault.

```
POST https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectionsauthorize/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apideck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectionsauthorize/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service_id": "string",
    "state": "string",
    "redirect_uri": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apideck/actions/connectionsauthorize/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service_id": "string",
      "state": "string",
      "redirect_uri": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `service_id` | string | yes |  |
| `state` | string | yes |  |
| `redirect_uri` | string | yes |  |
| `scope` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string |  |

## Native endpoint

Through the native Apideck API, this operation is `GET /vault/authorize/:service_id/:application_id` (base URL `https://unify.apideck.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/connectionsauthorize.md) for the provider-specific parameters and requirements.

