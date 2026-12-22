# Sentry IO: Query Explore Events

Queries table-format explore events in Sentry IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/query-explore-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/query-explore-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "dataset": "0",
    "field": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/query-explore-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "dataset": "0",
      "field": "string"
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
| `dataset` | list | yes | The Explore dataset to query, such as errors, transactions, spans, logs, or discover. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`. |
| `field` | string | yes | A single Sentry Explore field, function, or equation to include in the table result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Explore event rows. |
| `meta` | object | Field metadata returned by Explore. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/events/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-explore-events.md) for the provider-specific parameters and requirements.

