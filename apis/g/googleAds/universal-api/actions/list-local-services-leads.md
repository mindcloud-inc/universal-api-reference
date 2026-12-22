# Google Ads: List Local Services Leads

Retrieves local services leads from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-local-services-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-local-services-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT local_services_lead.id FROM local_services_lead LIMIT 50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-local-services-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT local_services_lead.id FROM local_services_lead LIMIT 50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID that owns the Google Ads resources (without dashes). Example: `1234567890`. |
| `query` | string | yes | GAQL query to list local services leads. Default: `SELECT local_services_lead.id, local_services_lead.category_id, local_services_lead.lead_status, local_services_lead.creation_date_time FROM local_services_lead ORDER BY local_services_lead.creation_date_time DESC LIMIT 50`. Example: `SELECT local_services_lead.id FROM local_services_lead LIMIT 50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "localServicesLead": {
        "categoryId": "string",
        "creationDateTime": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "leadStatus": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `localServicesLead.categoryId` | string |  |
| `localServicesLead.creationDateTime` | date |  |
| `localServicesLead.id` | string |  |
| `localServicesLead.leadStatus` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-local-services-leads.md) for the provider-specific parameters and requirements.

