# <img src="https://images.mindcloud.co/apps/icons/whop_1773158235188.png" alt="Whop logo" width="28" height="28"> Whop: Universal API

Whop: Sell digital products, memberships, and community access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whop/latest
- **Category:** Commerce
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whop.com/
- **Vendor API docs:** https://docs.whop.com/developer/api/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [List Forums](actions/list-forums.md) | read | Retrieves forums from Whop for a company. |
| [Retrieve Forum](actions/retrieve-forum.md) | read | Retrieves forum details from the Whop platform. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from the Whop platform. |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves company details from the Whop platform. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Whop for a company. |
| [Retrieve Lead](actions/retrieve-lead.md) | read | Retrieves lead details from the Whop platform. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Whop for a company. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves invoice details from the Whop platform. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Experiences](actions/list-experiences.md) | read | Retrieves experiences from Whop for a company. |
| [List Promo Codes](actions/list-promo-codes.md) | read | Retrieves promo codes from Whop for a company. |
| [Retrieve Experience](actions/retrieve-experience.md) | read | Retrieves experience details from the Whop platform. |
| [Retrieve Promo Code](actions/retrieve-promo-code.md) | read | Retrieves promo code details from the Whop platform. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Whop for a company. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Whop for a company. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves product details from the Whop platform. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves members from Whop for a company. |
| [Retrieve Member](actions/retrieve-member.md) | read | Retrieves member details from the Whop platform. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves subscription plans from Whop for a company. |
| [Retrieve Plan](actions/retrieve-plan.md) | read | Retrieves plan details from the Whop platform. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Memberships](actions/list-memberships.md) | read | Retrieves memberships from Whop for a company. |
| [Retrieve Membership](actions/retrieve-membership.md) | read | Retrieves membership details from the Whop platform. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [List Forum Posts](actions/list-forum-posts.md) | read | Retrieves forum posts from the Whop platform. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get OAuth User Info](actions/get-oauth-user-info.md) | read | Retrieves your OAuth user information from Whop. |

