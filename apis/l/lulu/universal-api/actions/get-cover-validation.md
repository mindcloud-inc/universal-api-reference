# Lulu: Get Cover Validation

Retrieves a cover validation record from Lulu.

```
POST https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-cover-validation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lulu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-cover-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "822044"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-cover-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "822044"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Cover validation record ID. Default: `822044`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        "string"
      ],
      "id": 1,
      "sourceUrl": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> |  |
| `id` | number |  |
| `sourceUrl` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Lulu API, this operation is `GET /validate-cover/{id}/` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cover-validation.md) for the provider-specific parameters and requirements.

