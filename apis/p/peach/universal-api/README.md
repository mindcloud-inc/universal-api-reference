# <img src="https://images.mindcloud.co/apps/icons/peach_1774900064843.png" alt="Peach logo" width="28" height="28"> Peach: Universal API

Peach is a fundraising and nonprofit management platform for campaigns, contacts, payments, transactions, and notes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peach/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.peach-in.com
- **Vendor API docs:** https://peach-organization.gitbook.io/peach/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transactions](actions/list-transactions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peach/actions/list-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Peach. |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read | Retrieves campaign performance statistics from Peach. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Peach. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Peach. |
| [Get Contact By Email](actions/get-contact-by-email.md) | read | Retrieves a contact from Peach by email address. |
| [Get Contact By ID](actions/get-contact-by-id.md) | read | Retrieves a contact from Peach by ID. |
| [Get Contact By Phone](actions/get-contact-by-phone.md) | read | Retrieves a contact from Peach by phone number. |
| [Get Contact By Tz](actions/get-contact-by-tz.md) | read | Retrieves a contact from Peach by tz identifier. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Peach. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a note for a contact in Peach. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Updates a subscription payment in Peach by canceling it. |
| [Change Subscription Charge Day](actions/change-subscription-charge-day.md) | update | Updates a subscription payment in Peach with a new charge day. |
| [Create One-Time Payment](actions/create-one-time-payment.md) | create | Creates a one-time payment in Peach. |
| [Create Subscription Payment](actions/create-subscription-payment.md) | create | Creates a subscription payment in Peach. |
| [Freeze Subscription](actions/freeze-subscription.md) | update | Updates a subscription payment in Peach by freezing it. |
| [Update Payment Field](actions/update-payment-field.md) | update | Updates a payment field in Peach. |
| [Update Subscription Additional Sum](actions/update-subscription-additional-sum.md) | update | Updates a subscription payment in Peach with a new recurring sum. |
| [Update Subscription Cycles](actions/update-subscription-cycles.md) | update | Updates a subscription payment in Peach with new billing cycles. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transaction records from Peach. |
| [List Transactions By Campaign](actions/list-transactions-by-campaign.md) | read | Retrieves transaction records from Peach by campaign ID. |

