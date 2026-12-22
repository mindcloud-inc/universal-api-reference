# Sentry IO: Retrieve Project Event Counts

Retrieves project event counts from Sentry IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-project-event-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-project-event-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "projectIdOrSlug": "my-project"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-project-event-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "projectIdOrSlug": "my-project"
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
| `projectIdOrSlug` | string | yes | The Sentry project ID or slug. Example: `my-project`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of events seen in the bucket. |
| `timestamp` | number | Normalized UNIX timestamp for the stats bucket. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /projects/:organization_id_or_slug/:project_id_or_slug/stats/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-project-event-counts.md) for the provider-specific parameters and requirements.

