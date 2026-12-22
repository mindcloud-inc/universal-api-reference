# Checkout Page Universal API Examples

These examples use the MindCloud API key and Checkout Page connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Checkout Pages

Retrieves checkout pages from Checkout Page.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/list-checkout-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/list-checkout-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "afterPaymentAction": "string",
      "allowDynamicDescription": true,
      "allowDynamicDiscountedFromPrice": true,
      "allowDynamicPlanIterations": true,
      "allowDynamicPrice": true,
      "allowDynamicRedirectUrl": true,
      "allowDynamicTitle": true,
      "checkoutAbandonment": {},
      "closePopupOnClickOutside": true,
      "confirmationCheckoutMessage": "string",
      "confirmationCheckoutTitle": "string",
      "confirmationEmailMessage": "ava@example.com",
      "confirmationEmailShowLogo": true,
      "confirmationEmailShowStoreName": true,
      "confirmationEmailSubject": "ava@example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customizeCheckoutConfirmation": true,
      "customizeEmailConfirmation": true,
      "enableFileAccessForInactiveSubscriptions": true,
      "fees": [
        {}
      ],
      "fields": [
        {}
      ],
      "funnelSteps": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "sellerId": "string",
      "slug": "string",
      "status": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Checkout Pages action reference](actions/list-checkout-pages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/checkoutPage/latest/actions/list-checkout-pages).

## Create Checkout Page

Creates a checkout page in Checkout Page.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/create-checkout-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/create-checkout-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "afterPaymentAction": "string",
      "allowDynamicDescription": true,
      "allowDynamicDiscountedFromPrice": true,
      "allowDynamicPlanIterations": true,
      "allowDynamicPrice": true,
      "allowDynamicRedirectUrl": true,
      "allowDynamicTitle": true,
      "checkoutAbandonment": {},
      "closePopupOnClickOutside": true,
      "confirmationCheckoutMessage": "string",
      "confirmationCheckoutTitle": "string",
      "confirmationEmailMessage": "ava@example.com",
      "confirmationEmailShowLogo": true,
      "confirmationEmailShowStoreName": true,
      "confirmationEmailSubject": "ava@example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customizeCheckoutConfirmation": true,
      "customizeEmailConfirmation": true,
      "enableFileAccessForInactiveSubscriptions": true,
      "fees": [
        {}
      ],
      "fields": [
        {}
      ],
      "funnelSteps": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "sellerId": "string",
      "slug": "string",
      "status": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Checkout Page action reference](actions/create-checkout-page.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/checkoutPage/latest/actions/create-checkout-page).
