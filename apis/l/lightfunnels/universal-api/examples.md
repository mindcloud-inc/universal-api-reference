# Lightfunnels Universal API Examples

These examples use the MindCloud API key and Lightfunnels connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Account Pixels



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-account-pixels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-account-pixels/run', {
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
      "account": {
        "facebook_pixels": [
          {}
        ],
        "snapchat_pixels": [
          {}
        ],
        "tiktok_pixels": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Account Pixels action reference](actions/retrieve-account-pixels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lightfunnels/latest/actions/retrieve-account-pixels).

## Add Products to Store



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/add-products-to-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/add-products-to-store/run', {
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
      "addProductsToStore": {
        "id": "string",
        "products": [
          {
            "id": "string"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

See the full [Add Products to Store action reference](actions/add-products-to-store.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lightfunnels/latest/actions/add-products-to-store).
