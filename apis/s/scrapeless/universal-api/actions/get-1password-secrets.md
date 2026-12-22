# Scrapeless: Get 1Password Secrets

Retrieves 1Password secrets from Scrapeless.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-1password-secrets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrapeless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-1password-secrets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "references[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-1password-secrets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "references[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `xApiToken` | string | no | API key for authentication |
| `references[]` | array<string> | yes | Array of 1Password secret reference paths for batch retrieval of multiple secrets. Each reference format: `op://[vault]/[item]/[field]` |

## Response

```json
{
  "success": true,
  "data": [
    {
      "secrets": {
        "error": "string",
        "reference": "string",
        "secret": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `secrets` | array<object> | List of secrets including both successfully retrieved secrets and error information for failed retrievals |
| `secrets.error` | string | Error message (if failed) |
| `secrets.reference` | string | The original reference path |
| `secrets.secret` | string | The secret value (if successful) |

## Native endpoint

Through the native Scrapeless API, this operation is `POST /browser/one-password/secrets` (base URL `https://api.scrapeless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-1password-secrets.md) for the provider-specific parameters and requirements.

