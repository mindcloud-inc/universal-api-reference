# NextDNS: Get Analytics Domains

Retrieves domain query counts from NextDNS analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-analytics-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextDNS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-analytics-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-analytics-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    },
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
| `profileId` | string | yes | NextDNS profile ID. Defaults to the profile ID stored on the connection when available. |
| `from` | date | no | Filter out entities with older date, inclusive. Example: `-7d`. |
| `to` | date | no | Filter out entities with newer or equal date, exclusive. Example: `2026-04-15T00:00:00Z`. |
| `limit` | number | no | Limit the number of results returned. Example: `10`. |
| `cursor` | string | no | Use the pagination cursor returned by the previous response. Example: `j2k3zl3b4v`. |
| `device` | string | no | Only get entities related to a specific device. Example: `__UNIDENTIFIED__`. |
| `status` | string | no | Filter by response status. Example: `blocked`. |
| `root` | boolean | no | When true, aggregate results by root domain. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "queries": 1,
      "root": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `queries` | number |  |
| `root` | string |  |

## Native endpoint

Through the native NextDNS API, this operation is `GET /profiles/:profile/analytics/domains` (base URL `https://api.nextdns.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-analytics-domains.md) for the provider-specific parameters and requirements.

