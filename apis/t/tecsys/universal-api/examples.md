# Tecsys Universal API Examples

These examples use the MindCloud API key and Tecsys connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Customers



```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-customers?connectionId=$CONNECTION_ID&customer=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "customer": "string"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-customers?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "Chargeto": "string",
      "Customer": "string",
      "Name": "Ava Chen",
      "OrganizationGroup": "string",
      "PrepaidOrCollect": "string",
      "SalesRepresentative": "string",
      "ShippingPriority": "string",
      "Status": "string",
      "Term": "string",
      "Warehouse": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Customers action reference](actions/search-customers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tecsys/latest/actions/search-customers).

## Create or Update Staging Order



```bash
curl -X POST "https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/create-or-update-staging-order" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID",
  "dmsStgOrdWebBc": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/create-or-update-staging-order', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    "dmsStgOrdWebBc": {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create or Update Staging Order action reference](actions/create-or-update-staging-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tecsys/latest/actions/create-or-update-staging-order).
