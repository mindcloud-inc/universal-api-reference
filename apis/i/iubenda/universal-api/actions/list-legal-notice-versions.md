# iubenda: List Legal Notice Versions

Retrieves legal notice versions from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notice-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notice-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "privacy_policy_v1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notice-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "privacy_policy_v1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Identifier of the legal notice Example: `privacy_policy_v1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of legal notice versions to return. Example: `10`. |
| `startingAfter` | number | no | Cursor for pagination across legal notice versions. Example: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `documents` | array<object> | Documents attached to this legal notice version. |
| `identifier` | string | Stable legal notice identifier. |
| `timestamp` | string | Legal notice version timestamp. |
| `version` | number | Legal notice version number. |

## Native endpoint

Through the native iubenda API, this operation is `GET /legal_notices/:identifier` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-legal-notice-versions.md) for the provider-specific parameters and requirements.

