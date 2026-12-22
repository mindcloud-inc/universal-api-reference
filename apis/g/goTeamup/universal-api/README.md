# <img src="https://images.mindcloud.co/apps/icons/go-teamup_1776104240154.png" alt="GoTeamup logo" width="28" height="28"> GoTeamup: Universal API

Fitness management software that helps businesses schedule classes, take payments, and manage the key parts of their operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goTeamup/latest
- **Category:** Productivity / Scheduling
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://goteamup.com/
- **Vendor API docs:** https://docs.goteamup.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Providers](actions/list-providers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-providers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Membership Categories](actions/list-membership-categories.md) | read | Finds membership categories in GoTeamup. |
| [List Offering Types Helper](actions/list-offering-types-helper.md) | read | Finds offering types in GoTeamup. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Provider Entitlements](actions/get-provider-entitlements.md) | read | Retrieves provider entitlements from GoTeamup. |
| [Retrieve Provider](actions/retrieve-provider.md) | read | Retrieves a provider from GoTeamup. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [List Discount Codes](actions/list-discount-codes.md) | read | Finds discount codes in GoTeamup. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in GoTeamup. |
| [List Customers](actions/list-customers.md) | read | Finds customers in GoTeamup. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from GoTeamup. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in GoTeamup. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Waivers](actions/list-waivers.md) | read | Finds waivers in GoTeamup. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Instructors](actions/list-instructors.md) | read | Finds instructors in GoTeamup. |
| [Retrieve Instructor](actions/retrieve-instructor.md) | read | Retrieves an instructor from GoTeamup. |
| [Retrieve Instructor Availability](actions/retrieve-instructor-availability.md) | read | Retrieves instructor availability from GoTeamup. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Finds events in GoTeamup. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Forms](actions/list-customer-forms.md) | read | Finds customer forms in GoTeamup. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Venues](actions/list-venues.md) | read | Finds venues in GoTeamup. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Customer Membership](actions/cancel-customer-membership.md) | update | Cancels an existing customer membership in GoTeamup. |
| [Create Customer Membership](actions/create-customer-membership.md) | create | Creates a new customer membership in GoTeamup. |
| [Create Membership](actions/create-membership.md) | create | Creates a new membership in GoTeamup. |
| [Get Customer Membership Usage](actions/get-customer-membership-usage.md) | read | Retrieves customer membership usage from GoTeamup. |
| [Get Membership Allotment](actions/get-membership-allotment.md) | read | Retrieves membership allotment details from GoTeamup. |
| [List Customer Memberships](actions/list-customer-memberships.md) | read | Finds customer memberships in GoTeamup. |
| [List Memberships](actions/list-memberships.md) | read | Finds memberships in GoTeamup. |
| [Retrieve Customer Membership](actions/retrieve-customer-membership.md) | read | Retrieves a customer membership from GoTeamup. |
| [Retrieve Membership](actions/retrieve-membership.md) | read | Retrieves a membership from GoTeamup. |
| [Update Membership](actions/update-membership.md) | update | Updates an existing membership in GoTeamup. |

### Offering Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offering Type Helper](actions/create-offering-type-helper.md) | create | Creates a new offering type in GoTeamup. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in GoTeamup. |
| [List Orders](actions/list-orders.md) | read | Finds orders in GoTeamup. |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an order from GoTeamup. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Finds products in GoTeamup. |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Providers](actions/list-providers.md) | read | Finds providers in GoTeamup. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [List Venues Helper](actions/list-venues-helper.md) | read | Finds venues in GoTeamup. |

