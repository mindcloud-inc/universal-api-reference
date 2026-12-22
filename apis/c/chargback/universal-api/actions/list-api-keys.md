# Chargback: List API Keys

Retrieves API key records from Chargback.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-api-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-api-keys/run', {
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
| `platform` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "key": "string",
      "platform": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string | API key creation timestamp. |
| `key` | string | API key value returned by Chargeback for the matching platform. |
| `platform` | string | Platform associated with the API key entry. |
| `updated` | string | API key last update timestamp. |

## Native endpoint

Through the native Chargback API, this operation is `GET /api/public/v1/api-keys/` (base URL `https://api.chargeback.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-keys.md) for the provider-specific parameters and requirements.

