# Fourthwall Universal API Examples

These examples use the MindCloud API key and Fourthwall connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Shop

Retrieves the current shop from Fourthwall.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "id": "string",
      "name": "Ava Chen",
      "publicDomain": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Shop action reference](actions/get-current-shop.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fourthwall/latest/actions/get-current-shop).

## Create Promotion

Creates a new promotion in Fourthwall.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/create-promotion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "MEMBERSHIPS_MULTI",
    "discount": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/create-promotion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "MEMBERSHIPS_MULTI",
      "discount": {}
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "appliesTo": {
        "type": "string"
      },
      "code": "string",
      "discount": {
        "percentage": 1,
        "shippingOption": "string",
        "type": "string"
      },
      "id": "string",
      "limits": {
        "maximumUsesNumber": 1,
        "oneUsePerCustomer": true
      },
      "requirements": {
        "minimumOrderValue": 1
      },
      "status": "string",
      "type": "string",
      "usageCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Promotion action reference](actions/create-promotion.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fourthwall/latest/actions/create-promotion).
