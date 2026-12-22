# iubenda: Get Legal Notice Version

Retrieves a legal notice version from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-legal-notice-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-legal-notice-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "codex_test_20260318_183536",
    "version": "3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-legal-notice-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "codex_test_20260318_183536",
      "version": "3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Identifier of the legal notice Example: `codex_test_20260318_183536`. |
| `version` | number | yes | Version of the legal notice Example: `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "documents": [
        {}
      ],
      "identifier": "string",
      "timestamp": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Legal notice content for the requested version. |
| `documents` | array<object> | Documents attached to this legal notice version. |
| `identifier` | string | Stable legal notice identifier. |
| `timestamp` | string | Legal notice version timestamp. |
| `version` | number | Legal notice version number. |

## Native endpoint

Through the native iubenda API, this operation is `GET /legal_notices/:identifier/:version` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-legal-notice-version.md) for the provider-specific parameters and requirements.

