# Logo.dev: Describe Company

Retrieves company details from Logo.dev by domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/logodev/actions/describe-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logo.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logodev/actions/describe-company/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logodev/actions/describe-company/run', {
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
| `domain` | string | yes | Company domain to describe. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blurhash": "string",
      "colors": [
        {}
      ],
      "description": "string",
      "domain": "string",
      "indexed_at": "2026-05-07T12:00:00.000Z",
      "logo": "string",
      "name": "Ava Chen",
      "socials": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blurhash` | string |  |
| `colors` | array<object> |  |
| `description` | string |  |
| `domain` | string |  |
| `indexed_at` | date |  |
| `logo` | string |  |
| `name` | string |  |
| `socials` | object |  |

## Native endpoint

Through the native Logo.dev API, this operation is `GET /describe/:domain` (base URL `https://api.logo.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-company.md) for the provider-specific parameters and requirements.

