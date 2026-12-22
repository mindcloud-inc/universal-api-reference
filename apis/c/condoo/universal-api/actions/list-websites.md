# condoo: List Websites

Retrieves websites from condoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-websites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a condoo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-websites/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-websites/run', {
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
| `domainId` | number | no | Optional custom domain ID. |
| `isEnabled` | boolean | no | Optional enabled-state selector. |
| `search` | string | no | Optional search string. |
| `searchBy` | string | no | Optional search field. Allowed value: domain. |
| `trackingType` | string | no | Optional tracking type. Allowed values: normal, lightweight. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bot_exclusion_is_enabled": true,
      "datetime": "2026-05-07T12:00:00.000Z",
      "email_reports_is_enabled": true,
      "email_reports_last_date": "2026-05-07T12:00:00.000Z",
      "events_children_is_enabled": true,
      "excluded_ips": "string",
      "host": "string",
      "id": 1,
      "ip_storage_is_enabled": true,
      "is_enabled": true,
      "last_datetime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "outbound_clicks_is_enabled": true,
      "path": "string",
      "pixel_key": "string",
      "public_statistics_is_enabled": true,
      "public_statistics_password": "string",
      "query_parameters_tracking_is_enabled": true,
      "scheme": "string",
      "sessions_replays_is_enabled": true,
      "tracking_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot_exclusion_is_enabled` | boolean |  |
| `datetime` | date |  |
| `email_reports_is_enabled` | boolean |  |
| `email_reports_last_date` | date |  |
| `events_children_is_enabled` | boolean |  |
| `excluded_ips` | string |  |
| `host` | string |  |
| `id` | number |  |
| `ip_storage_is_enabled` | boolean |  |
| `is_enabled` | boolean |  |
| `last_datetime` | date |  |
| `name` | string |  |
| `outbound_clicks_is_enabled` | boolean |  |
| `path` | string |  |
| `pixel_key` | string |  |
| `public_statistics_is_enabled` | boolean |  |
| `public_statistics_password` | string |  |
| `query_parameters_tracking_is_enabled` | boolean |  |
| `scheme` | string |  |
| `sessions_replays_is_enabled` | boolean |  |
| `tracking_type` | string |  |

## Native endpoint

Through the native condoo API, this operation is `GET /websites/` (base URL `https://trk.condoo.systems/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-websites.md) for the provider-specific parameters and requirements.

