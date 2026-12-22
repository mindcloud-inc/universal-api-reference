# iubenda: List Legal Notices

Retrieves legal notices from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-legal-notices/run', {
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
| `identifier` | string | no | Filter by an exact legal notice identifier. Example: `privacy_policy_v1`. |
| `version` | number | no | Filter by an exact legal notice version. Example: `3`. |
| `language` | string | no | Filter legal notices by content language such as en or it. Example: `en`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `legalNoticeId` | string | no | Filter by an exact legal notice ID. Example: `0_privacy_policy`. |
| `fromTime` | string | no | Return legal notices from this timestamp onward. Example: `2026-03-01T00:00:00Z`. |
| `toTime` | string | no | Return legal notices up to this timestamp. Example: `2026-03-18T23:59:59Z`. |
| `startingAfterIdentifier` | string | no | Cursor identifier component for legal notice pagination. Example: `privacy_policy_v1`. |
| `startingAfterVersion` | number | no | Cursor version component for legal notice pagination. Example: `3`. |
| `limit` | number | no | Maximum number of legal notices to return. Example: `25`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": {},
      "id": "string",
      "identifier": "string",
      "owner_id": "string",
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
| `content` | object | Legal notice content keyed by language code. |
| `id` | string | Unique legal notice identifier for this stored revision. |
| `identifier` | string | Stable legal notice identifier. |
| `owner_id` | string | Identifier of the iubenda account owner. |
| `timestamp` | string | Legal notice timestamp. |
| `version` | number | Legal notice version number. |

## Native endpoint

Through the native iubenda API, this operation is `GET /legal_notices` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-legal-notices.md) for the provider-specific parameters and requirements.

