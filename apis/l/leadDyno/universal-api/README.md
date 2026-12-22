# <img src="https://images.mindcloud.co/apps/icons/lead-dyno_1778097698529.png" alt="LeadDyno logo" width="28" height="28"> LeadDyno: Universal API

Manage affiliates, leads, commissions, purchases, and campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadDyno/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leaddyno.com
- **Vendor API docs:** https://app.theneo.io/leaddyno/leaddyno-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Total Lead Count](actions/retrieve-total-lead-count.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/retrieve-total-lead-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Affiliate

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Affiliate](actions/approve-affiliate.md) | update | Approves an affiliate account in LeadDyno. |
| [Archive Affiliate](actions/archive-affiliate.md) | update | Archives an affiliate account in LeadDyno. |
| [Create Affiliate](actions/create-affiliate.md) | create | Creates a new affiliate in LeadDyno. |
| [List Affiliates](actions/list-affiliates.md) | read | Retrieves affiliates from your LeadDyno account. |
| [Reject Affiliate](actions/reject-affiliate.md) | update | Rejects an affiliate account in LeadDyno. |
| [Retrieve Affiliate By Code](actions/retrieve-affiliate-by-code.md) | read | Retrieves an affiliate from LeadDyno by affiliate code. |
| [Retrieve Affiliate By Email](actions/retrieve-affiliate-by-email.md) | read | Retrieves an affiliate from LeadDyno by email. |
| [Retrieve Affiliate By ID](actions/retrieve-affiliate-by-id.md) | read | Retrieves an affiliate from LeadDyno by ID. |
| [Unarchive Affiliate](actions/unarchive-affiliate.md) | update | Unarchives an affiliate account in LeadDyno. |
| [Update Affiliate](actions/update-affiliate.md) | update | Updates an existing affiliate in LeadDyno. |

### Affiliate Commission

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Affiliate Commissions](actions/retrieve-affiliate-commissions.md) | read | Retrieves commissions for a specific affiliate in LeadDyno. |

### Affiliate Commission Total

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Affiliate Commission Total](actions/retrieve-affiliate-commission-total.md) | read | Retrieves commission totals for a specific affiliate in LeadDyno. |

### Affiliate Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Affiliate Leads](actions/retrieve-affiliate-leads.md) | read | Retrieves leads for a specific affiliate in LeadDyno. |

### Affiliate Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Affiliate Purchases](actions/retrieve-affiliate-purchases.md) | read | Retrieves purchases for a specific affiliate in LeadDyno. |

### Affiliate Sign-in Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Affiliate Sign-In Link](actions/generate-affiliate-sign-in-link.md) | read | Generates a time-limited sign-in link for an affiliate in LeadDyno. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your LeadDyno account. |
| [Retrieve Campaign By ID](actions/retrieve-campaign-by-id.md) | read | Retrieves a campaign from LeadDyno by ID. |

### Commission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Affiliate Commission](actions/create-affiliate-commission.md) | create | Creates a new commission for an affiliate in LeadDyno. |
| [List Commissions](actions/list-commissions.md) | read | Retrieves commissions from your LeadDyno account. |
| [Mark Commissions As Paid](actions/mark-commissions-as-paid.md) | update | Marks affiliate commissions as paid for a purchase in LeadDyno. |

### Commission Totals

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Commission Totals](actions/retrieve-commission-totals.md) | read | Retrieves commission totals from your LeadDyno account. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in LeadDyno. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from your LeadDyno account. |
| [Retrieve Lead By Email](actions/retrieve-lead-by-email.md) | read | Retrieves a lead from LeadDyno by email. |
| [Retrieve Lead By ID](actions/retrieve-lead-by-id.md) | read | Retrieves a lead from LeadDyno by ID. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in LeadDyno. |

### Lead Count

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Total Lead Count](actions/retrieve-total-lead-count.md) | read | Retrieves the total number of leads in LeadDyno. |

### Lead Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Lead Purchases](actions/retrieve-lead-purchases.md) | read | Retrieves purchases for a specific lead in LeadDyno. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Purchase](actions/approve-purchase.md) | update | Approves a pending purchase in LeadDyno. |
| [Create Purchase](actions/create-purchase.md) | create | Creates a new purchase in LeadDyno. |
| [List Purchases](actions/list-purchases.md) | read | Retrieves purchases from your LeadDyno account. |
| [Reject Purchase](actions/reject-purchase.md) | update | Rejects a pending purchase in LeadDyno. |
| [Retrieve Purchase By Code](actions/retrieve-purchase-by-code.md) | read | Retrieves a purchase from LeadDyno by purchase code. |
| [Retrieve Purchase By ID](actions/retrieve-purchase-by-id.md) | read | Retrieves a purchase from LeadDyno by ID. |
| [Update Purchase](actions/update-purchase.md) | update | Updates an existing purchase in LeadDyno. |

### Purchase Commission

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Purchase Commissions](actions/retrieve-purchase-commissions.md) | read | Retrieves commissions for a specific purchase in LeadDyno. |

### Purchase Count

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Total Purchase Count](actions/retrieve-total-purchase-count.md) | read | Retrieves the total number of purchases in LeadDyno. |

### Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Visitor](actions/create-visitor.md) | create | Creates a new visitor in LeadDyno. |
| [List Visitors](actions/list-visitors.md) | read | Retrieves visitors from your LeadDyno account. |

### Visitor Count

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Total Visitor Count](actions/retrieve-total-visitor-count.md) | read | Retrieves the total number of visitors in LeadDyno. |

