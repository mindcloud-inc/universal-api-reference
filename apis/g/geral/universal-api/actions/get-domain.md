# Geral: Get Domain

Retrieves a custom domain from Geral by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | number | yes | The domain ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom_index_url": "https://example.com",
      "datetime": "2026-05-07T12:00:00.000Z",
      "host": "string",
      "id": 1,
      "is_enabled": true,
      "last_datetime": "2026-05-07T12:00:00.000Z",
      "scheme": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `custom_index_url` | string | Custom index URL. |
| `datetime` | date | Creation timestamp. |
| `host` | string | Domain host. |
| `id` | number | Domain ID. |
| `is_enabled` | boolean | Whether the domain is enabled. |
| `last_datetime` | date | Last update timestamp. |
| `scheme` | string | Domain URL scheme. |

## Native endpoint

Through the native Geral API, this operation is `GET /domains/:domain_id` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain.md) for the provider-specific parameters and requirements.

