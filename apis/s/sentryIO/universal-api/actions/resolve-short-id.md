# Sentry IO: Resolve Short ID

Retrieves Sentry IO issue details by short ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-short-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-short-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "issueId": "PROJECT-123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-short-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "issueId": "PROJECT-123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationIdOrSlug` | string | yes | The Sentry organization ID or slug. Example: `my-org`. |
| `issueId` | string | yes | The short issue ID to resolve, such as PROJECT-123. Example: `PROJECT-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "group": {},
      "groupId": "string",
      "organizationSlug": "string",
      "projectSlug": "string",
      "shortId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `group` | object | Resolved issue group object. |
| `groupId` | string | Resolved issue group ID. |
| `organizationSlug` | string | Organization slug. |
| `projectSlug` | string | Project slug for the issue. |
| `shortId` | string | Short issue ID. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/shortids/:issue_id/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resolve-short-id.md) for the provider-specific parameters and requirements.

