# Sentry IO: List Organization Issues

Retrieves issues from a Sentry IO organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-issues/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-organization-issues/run', {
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
| `query` | string | no | Optional Sentry structured search query. Leave blank for Sentry's default unresolved issue query; pass an empty query value to request all results. Example: `is:unresolved`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | no | Optional Sentry project ID. Sentry also accepts -1 for all available projects. Example: `-1`. |
| `statsPeriod` | string | no | Optional time range such as 24h, 7d, or 14d for issue stats. Example: `24h`. |
| `sort` | list | no | Optional Sentry issue sort such as date, freq, inbox, new, recommended, trends, or user. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`. |
| `cursor` | string | no | Optional Sentry pagination cursor from the Link header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": "string",
      "firstSeen": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastSeen": "2026-05-07T12:00:00.000Z",
      "level": "string",
      "permalink": "https://example.com",
      "project": {},
      "shortId": "string",
      "status": "string",
      "title": "string",
      "userCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | string | Event count for the issue |
| `firstSeen` | date | First seen timestamp |
| `id` | string | Sentry issue ID |
| `lastSeen` | date | Last seen timestamp |
| `level` | string | Issue severity level |
| `permalink` | string | Sentry issue URL |
| `project` | object | Project summary for the issue |
| `shortId` | string | Human-readable short issue ID |
| `status` | string | Issue status |
| `title` | string | Issue title |
| `userCount` | number | Number of users affected |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/issues/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-issues.md) for the provider-specific parameters and requirements.

