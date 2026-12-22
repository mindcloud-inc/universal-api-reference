# Sentry IO: List Organization Releases

Retrieves releases from a Sentry IO organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-releases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-releases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-releases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateReleased": "2026-05-07T12:00:00.000Z",
      "projects": [
        {}
      ],
      "shortVersion": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | date | Release creation timestamp. |
| `dateReleased` | date | Release timestamp. |
| `projects` | array<object> | Projects in the release. |
| `shortVersion` | string | Short release version. |
| `version` | string | Release version. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/releases/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-releases.md) for the provider-specific parameters and requirements.

