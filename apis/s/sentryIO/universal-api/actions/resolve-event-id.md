# Sentry IO: Resolve Event ID

Resolves a Sentry IO event ID to event details.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-event-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-event-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "eventId": "9fac2ceed9344f2bbfdd1fdacb0ed9b1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/resolve-event-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "eventId": "9fac2ceed9344f2bbfdd1fdacb0ed9b1"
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
| `eventId` | string | yes | The Sentry event ID to resolve. Example: `9fac2ceed9344f2bbfdd1fdacb0ed9b1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": {},
      "eventId": "string",
      "groupId": "string",
      "organizationSlug": "string",
      "projectSlug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event` | object | Resolved event object. |
| `eventId` | string | Resolved event ID. |
| `groupId` | string | Associated issue group ID, when present. |
| `organizationSlug` | string | Organization slug for the event. |
| `projectSlug` | string | Project slug for the event. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/eventids/:event_id/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resolve-event-id.md) for the provider-specific parameters and requirements.

