# Leadfeeder: Get Leads For Custom Feed

Retrieves leads for a custom feed in Leadfeeder by date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-custom-feed-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadfeeder `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-custom-feed-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customFeedId": "all_leads",
    "startDate": "2026-04-01",
    "endDate": "2026-04-13"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-custom-feed-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customFeedId": "all_leads",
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
| `customFeedId` | string | yes | Example: `all_leads`. |
| `startDate` | date | yes | Example: `2026-04-01`. |
| `endDate` | date | yes | Example: `2026-04-13`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "assignee": "string",
        "business_id": "string",
        "crm_lead_id": 1,
        "crm_organization_id": "string",
        "emailed_to": "ava@example.com",
        "employee_count": 1,
        "employees_range": {},
        "facebook_url": "https://example.com",
        "first_visit_date": "string",
        "industries": [
          {}
        ],
        "industry": "string",
        "last_visit_date": "string",
        "linkedin_url": "https://example.com",
        "logo_url": "https://example.com",
        "name": "Ava Chen",
        "phone": "string",
        "revenue": "string",
        "status": "string",
        "tags": [
          "string"
        ],
        "twitter_handle": "string",
        "view_in_leadfeeder": "string",
        "visits": 1,
        "website_url": "https://example.com"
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
| `attributes.assignee` | string |  |
| `attributes.business_id` | string |  |
| `attributes.crm_lead_id` | number |  |
| `attributes.crm_organization_id` | string |  |
| `attributes.emailed_to` | string |  |
| `attributes.employee_count` | number |  |
| `attributes.employees_range` | object |  |
| `attributes.facebook_url` | string |  |
| `attributes.first_visit_date` | string |  |
| `attributes.industries` | array<object> |  |
| `attributes.industry` | string |  |
| `attributes.last_visit_date` | string |  |
| `attributes.linkedin_url` | string |  |
| `attributes.logo_url` | string |  |
| `attributes.name` | string |  |
| `attributes.phone` | string |  |
| `attributes.revenue` | string |  |
| `attributes.status` | string |  |
| `attributes.tags` | array<string> |  |
| `attributes.twitter_handle` | string |  |
| `attributes.view_in_leadfeeder` | string |  |
| `attributes.visits` | number |  |
| `attributes.website_url` | string |  |
| `id` | string |  |
| `relationships.location.data.id` | string |  |
| `relationships.location.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Leadfeeder API, this operation is `GET /accounts/:accountId/custom-feeds/:customFeedId/leads` (base URL `https://api.leadfeeder.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-custom-feed-leads.md) for the provider-specific parameters and requirements.

