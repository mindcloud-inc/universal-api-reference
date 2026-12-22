# Logo.dev: Search Company Domains

Finds company domains in Logo.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logo.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Brand name query. |
| `strategy` | string | no | Search strategy: typeahead or match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "logo_url": "https://example.com",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `logo_url` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Logo.dev API, this operation is `GET /search` (base URL `https://api.logo.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-company-domains.md) for the provider-specific parameters and requirements.

