# Google Ads: List Billing Setups

Retrieves billing setups from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-billing-setups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-billing-setups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT billing_setup.id, billing_setup.status FROM billing_setup LIMIT 50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-billing-setups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT billing_setup.id, billing_setup.status FROM billing_setup LIMIT 50"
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
| `query` | string | yes | GAQL query to list billing setup resources. Default: `SELECT billing_setup.id, billing_setup.status, billing_setup.start_date_time, billing_setup.end_date_time FROM billing_setup ORDER BY billing_setup.id DESC LIMIT 50`. Example: `SELECT billing_setup.id, billing_setup.status FROM billing_setup LIMIT 50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingSetup": {
        "id": "string",
        "resourceName": "Ava Chen",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingSetup.id` | string |  |
| `billingSetup.resourceName` | string |  |
| `billingSetup.status` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-billing-setups.md) for the provider-specific parameters and requirements.

