# Chargback: Regenerate API Key

Regenerates an existing API key in Chargback.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargback/actions/regenerate-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/regenerate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "platform": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargback/actions/regenerate-api-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "platform": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `platform` | string | yes |  |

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
| `created` | string | Original API key creation timestamp. |
| `key` | string | Regenerated API key value returned once by Chargeback. |
| `platform` | string | Platform for the regenerated API key. |
| `updated` | string | API key regeneration timestamp. |

## Native endpoint

Through the native Chargback API, this operation is `PATCH /api/public/v1/api-keys/regenerate/` (base URL `https://api.chargeback.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/regenerate-api-key.md) for the provider-specific parameters and requirements.

