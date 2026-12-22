# Rye: Get Brand By Domain

Finds a brand in Rye by domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-brand-by-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rye `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-brand-by-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rye/actions/get-brand-by-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "marketplace": "string",
      "supported": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `marketplace` | string |  |
| `supported` | boolean |  |

## Native endpoint

Through the native Rye API, this operation is `GET /api/v1/brands/domain/{domain}` (base URL `https://staging.api.rye.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brand-by-domain.md) for the provider-specific parameters and requirements.

