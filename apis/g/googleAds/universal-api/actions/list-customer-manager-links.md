# Google Ads: List Customer Manager Links

Retrieves customer manager links from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-manager-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-manager-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT customer_manager_link.manager_customer, customer_manager_link.status FROM customer_manager_link"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-manager-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT customer_manager_link.manager_customer, customer_manager_link.status FROM customer_manager_link"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list<string> | yes | Customer ID to query (without dashes). Example: `1234567890`. |
| `query` | string | yes | GAQL query for customer_manager_link visibility. Default: `SELECT customer_manager_link.manager_customer, customer_manager_link.resource_name, customer_manager_link.status FROM customer_manager_link`. Example: `SELECT customer_manager_link.manager_customer, customer_manager_link.status FROM customer_manager_link`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerManagerLink": {
        "managerCustomer": "https://example.com",
        "resourceName": "https://example.com",
        "status": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerManagerLink.managerCustomer` | string |  |
| `customerManagerLink.resourceName` | string |  |
| `customerManagerLink.status` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-manager-links.md) for the provider-specific parameters and requirements.

