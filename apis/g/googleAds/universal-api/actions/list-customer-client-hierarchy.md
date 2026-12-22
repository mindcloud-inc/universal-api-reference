# Google Ads: List Customer Client Hierarchy

Retrieves customer client hierarchy from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-client-hierarchy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-client-hierarchy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT customer_client.client_customer, customer_client.descriptive_name FROM customer_client"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-client-hierarchy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT customer_client.client_customer, customer_client.descriptive_name FROM customer_client"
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
| `query` | string | yes | GAQL query for customer_client hierarchy. Default: `SELECT customer_client.client_customer, customer_client.descriptive_name, customer_client.level, customer_client.manager, customer_client.currency_code, customer_client.time_zone, customer_client.status FROM customer_client ORDER BY customer_client.level, customer_client.descriptive_name`. Example: `SELECT customer_client.client_customer, customer_client.descriptive_name FROM customer_client`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerClient": {
        "clientCustomer": "string",
        "currencyCode": "string",
        "descriptiveName": "Ava Chen",
        "level": "string",
        "manager": true,
        "resourceName": "Ava Chen",
        "status": "string",
        "timeZone": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerClient.clientCustomer` | string |  |
| `customerClient.currencyCode` | string |  |
| `customerClient.descriptiveName` | string |  |
| `customerClient.level` | string |  |
| `customerClient.manager` | boolean |  |
| `customerClient.resourceName` | string |  |
| `customerClient.status` | string |  |
| `customerClient.timeZone` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-client-hierarchy.md) for the provider-specific parameters and requirements.

