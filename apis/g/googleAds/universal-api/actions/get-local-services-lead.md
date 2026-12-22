# Google Ads: Get Local Services Lead

Retrieves a local services lead from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-local-services-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-local-services-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT local_services_lead.id FROM local_services_lead WHERE local_services_lead.resource_name = '\''customers/1234567890/localServicesLeads/LEAD_ID'\'' LIMIT 1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-local-services-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT local_services_lead.id FROM local_services_lead WHERE local_services_lead.resource_name = 'customers/1234567890/localServicesLeads/LEAD_ID' LIMIT 1"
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
| `query` | string | yes | GAQL query to retrieve a specific local services lead. Example: `SELECT local_services_lead.id FROM local_services_lead WHERE local_services_lead.resource_name = 'customers/1234567890/localServicesLeads/LEAD_ID' LIMIT 1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | no | Optional local services lead ID for convenience when composing a query. Example: `LEAD_ID`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldMask": "string",
      "queryResourceConsumption": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldMask` | string |  |
| `queryResourceConsumption` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-local-services-lead.md) for the provider-specific parameters and requirements.

