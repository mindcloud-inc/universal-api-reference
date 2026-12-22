# <img src="https://images.mindcloud.co/apps/icons/xola_1775248433383.png" alt="Xola logo" width="28" height="28"> Xola: Universal API

Manage bookings, availability, products, and guest payments in Xola

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xola/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.xola.com
- **Vendor API docs:** https://developers.xola.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Experiences](actions/list-experiences.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xola/actions/list-experiences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Affiliate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Affiliate](actions/create-affiliate.md) | create | Creates a new affiliate for a seller in Xola. |
| [Update Affiliate](actions/update-affiliate.md) | update | Updates an existing affiliate in Xola. |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Availability](actions/get-batch-availability.md) | read | Retrieves batch availability from Xola. |
| [Get Experience Availability](actions/get-experience-availability.md) | read | Retrieves availability for an experience from Xola. |

### Button

| Action | Operation | Description |
| --- | --- | --- |
| [Create Button](actions/create-button.md) | create | Creates a new button in Xola. |
| [List Buttons](actions/list-buttons.md) | read | Finds buttons in Xola. |
| [Retrieve Button](actions/retrieve-button.md) | read | Retrieves a button from Xola by ID. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Finds categories in Xola. |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in Xola. |
| [List Coupons](actions/list-coupons.md) | read | Finds coupons in Xola. |
| [Retrieve Coupon](actions/retrieve-coupon.md) | read | Retrieves a coupon from Xola by ID. |

### Demographic

| Action | Operation | Description |
| --- | --- | --- |
| [List Demographics](actions/list-demographics.md) | read | Finds demographics in Xola. |
| [Retrieve Demographic](actions/retrieve-demographic.md) | read | Retrieves a demographic from Xola by ID. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Xola. |

### Experience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Experience](actions/create-experience.md) | create | Creates a new experience in Xola. |
| [List Experiences](actions/list-experiences.md) | read | Finds experiences in Xola. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Xola. |
| [List Forms](actions/list-forms.md) | read | Finds forms in Xola. |
| [Retrieve Form](actions/retrieve-form.md) | read | Retrieves a form from Xola by ID. |

### Gift

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gift](actions/create-gift.md) | create | Creates a new gift in Xola. |
| [List Gifts](actions/list-gifts.md) | read | Finds gifts in Xola. |

### Guide

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guide](actions/create-guide.md) | create | Creates a new guide for a seller in Xola. |
| [List Guides](actions/list-guides.md) | read | Finds guides for a seller in Xola. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an order from Xola by ID. |

### Order Form

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Order Form](actions/retrieve-order-form.md) | read | Retrieves the form for an order in Xola. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/create-package.md) | create | Creates a new package in Xola. |
| [List Packages](actions/list-packages.md) | read | Finds packages in Xola. |
| [Update Package](actions/update-package.md) | update | Updates an existing package in Xola. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Finds transactions in Xola. |
| [Retrieve Transaction](actions/retrieve-transaction.md) | read | Retrieves a transaction from Xola by ID. |

