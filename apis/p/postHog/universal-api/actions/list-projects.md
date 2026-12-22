# PostHog: List Projects

Retrieves projects from a PostHog organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostHog `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | list | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessControl": true,
      "apiToken": "string",
      "completedSnippetOnboarding": true,
      "hasCompletedOnboardingFor": {
        "productAnalytics": true
      },
      "id": 1,
      "ingestedEvent": true,
      "isDemo": true,
      "name": "Ava Chen",
      "organization": "string",
      "timezone": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessControl` | boolean |  |
| `apiToken` | string |  |
| `completedSnippetOnboarding` | boolean |  |
| `hasCompletedOnboardingFor.productAnalytics` | boolean |  |
| `id` | number |  |
| `ingestedEvent` | boolean |  |
| `isDemo` | boolean |  |
| `name` | string |  |
| `organization` | string |  |
| `timezone` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native PostHog API, this operation is `GET /organizations/:organizationId/projects` (base URL `https://us.posthog.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

