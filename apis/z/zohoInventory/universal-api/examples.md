# Zoho Inventory Universal API Examples

These examples use the MindCloud API key and Zoho Inventory connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Organizations

Retrieves organizations from Zoho Inventory.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run', {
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
      "country": "string",
      "country_code": "string",
      "currency_code": "string",
      "email": "ava@example.com",
      "is_default_org": true,
      "is_org_active": true,
      "name": "Ava Chen",
      "org_joined_app_list": [
        "string"
      ],
      "organization_id": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Organizations action reference](actions/list-organizations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoInventory/latest/actions/list-organizations).

## Confirm Sales Order

Marks a sales order as confirmed in Zoho Inventory.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/confirm-sales-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "salesOrderId": "string",
    "organizationId": "{{credentials.organizationId}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/confirm-sales-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "salesOrderId": "string",
      "organizationId": "{{credentials.organizationId}}"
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
      "code": 1,
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Confirm Sales Order action reference](actions/confirm-sales-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoInventory/latest/actions/confirm-sales-order).
