# Eduzz Universal API Examples

These examples use the MindCloud API key and Eduzz connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Profile

Retrieves the logged-in user profile from Eduzz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/get-account-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/get-account-profile/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Account Profile action reference](actions/get-account-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eduzz/latest/actions/get-account-profile).

## Create Checkout Cart

Creates a checkout cart in Eduzz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/create-checkout-cart/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/create-checkout-cart/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Create Checkout Cart action reference](actions/create-checkout-cart.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eduzz/latest/actions/create-checkout-cart).
