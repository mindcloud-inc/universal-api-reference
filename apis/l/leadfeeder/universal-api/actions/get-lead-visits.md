# Leadfeeder: Get Lead Visits

Retrieves visits for a lead in Leadfeeder by date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-lead-visits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadfeeder `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-lead-visits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string",
    "startDate": "2026-04-01",
    "endDate": "2026-04-13"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-lead-visits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string",
      "startDate": "2026-04-01",
      "endDate": "2026-04-13"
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
| `leadId` | string | yes |  |
| `startDate` | date | yes | Example: `2026-04-01`. |
| `endDate` | date | yes | Example: `2026-04-13`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "adobe_cookies": [
          {}
        ],
        "campaign": "string",
        "country_code": "string",
        "date": "string",
        "device_type": "string",
        "hour": 1,
        "keyword": "string",
        "landing_page_path": "string",
        "lead_id": "string",
        "lf_client_id": 1,
        "medium": "string",
        "page_depth": 1,
        "query_term": "string",
        "referring_url": "https://example.com",
        "source": "string",
        "started_at": "string",
        "visit_length": 1,
        "visit_route": [
          {}
        ],
        "visitor_email": "ava@example.com",
        "visitor_first_name": "Ava",
        "visitor_last_name": "Chen"
      },
      "id": "string",
      "relationships": {
        "location": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.adobe_cookies` | array<object> |  |
| `attributes.campaign` | string |  |
| `attributes.country_code` | string |  |
| `attributes.date` | string |  |
| `attributes.device_type` | string |  |
| `attributes.hour` | number |  |
| `attributes.keyword` | string |  |
| `attributes.landing_page_path` | string |  |
| `attributes.lead_id` | string |  |
| `attributes.lf_client_id` | number |  |
| `attributes.medium` | string |  |
| `attributes.page_depth` | number |  |
| `attributes.query_term` | string |  |
| `attributes.referring_url` | string |  |
| `attributes.source` | string |  |
| `attributes.started_at` | string |  |
| `attributes.visit_length` | number |  |
| `attributes.visit_route` | array<object> |  |
| `attributes.visitor_email` | string |  |
| `attributes.visitor_first_name` | string |  |
| `attributes.visitor_last_name` | string |  |
| `id` | string |  |
| `relationships.location.data.id` | string |  |
| `relationships.location.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Leadfeeder API, this operation is `GET /accounts/:accountId/leads/:leadId/visits` (base URL `https://api.leadfeeder.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-lead-visits.md) for the provider-specific parameters and requirements.

