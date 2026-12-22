# <img src="https://images.mindcloud.co/apps/icons/outseta_1773840096750.png" alt="Outseta logo" width="28" height="28"> Outseta: Universal API

Manage memberships, CRM, billing, and member email with Outseta

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/outseta/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.outseta.com
- **Vendor API docs:** https://documenter.getpostman.com/view/3613332/outseta-rest-api-v1/7TNfr6k

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outseta/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Billing Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Invoice](actions/add-new-invoice.md) | create | Creates a new invoice in Outseta. |

### Billing Invoice Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Add First Time Subscription Preview](actions/add-first-time-subscription-preview.md) | create | Retrieves a first-time subscription charge preview from Outseta. |
| [Change Subscription Preview](actions/change-subscription-preview.md) | update | Retrieves a subscription change preview from Outseta. |

### Billing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves a list of plans from Outseta. |

### Billing Plan Family

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Families](actions/list-plan-families.md) | read | Retrieves a list of plan families from Outseta. |

### Billing Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Add Add-On to Subscription](actions/add-add-on-to-subscription.md) | create | Adds an add-on to a subscription in Outseta. |
| [Add Discount to Subscription](actions/add-discount-to-subscription.md) | create | Adds a discount to a subscription in Outseta. |
| [Add First Time Subscription](actions/add-first-time-subscription.md) | update | Adds a first-time subscription in Outseta. |
| [Change Subscription](actions/change-subscription.md) | update | Changes an existing subscription in Outseta. |
| [Extend Trial Subscription](actions/extend-trial-subscription.md) | update | Extends a trial subscription in Outseta. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Outseta. |

### Billing Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Add Invoice Payment](actions/add-invoice-payment.md) | create | Creates an invoice payment in Outseta. |
| [List Transactions by Account](actions/list-transactions-by-account.md) | read | Retrieves account transactions from Outseta. |

### Crm Account

| Action | Operation | Description |
| --- | --- | --- |
| [Add Account with Existing Person](actions/add-account-with-existing-person.md) | create | Creates an account with an existing person in Outseta. |
| [Add Account with New Person](actions/add-account-with-new-person.md) | create | Creates an account with a new person in Outseta. |
| [Add Account with Subscription](actions/add-account-with-subscription.md) | create | Creates an account with a subscription in Outseta. |
| [Add Existing Person to Existing Account](actions/add-existing-person-to-existing-account.md) | create | Adds an existing person to an existing account in Outseta. |
| [Add New Person to Existing Account](actions/add-new-person-to-existing-account.md) | create | Adds a new person to an existing account in Outseta. |
| [Cancel Account](actions/cancel-account.md) | update | Cancels an existing account in Outseta. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Outseta. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of accounts from Outseta. |
| [Register Account](actions/register-account.md) | create | Registers an account in Outseta. |
| [Remove Cancellation](actions/remove-cancellation.md) | update | Removes an account cancellation in Outseta. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Outseta. |

### Crm Account Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Person from Account](actions/remove-person-from-account.md) | delete | Removes a person from an account in Outseta. |
| [Update Person Account Membership](actions/update-person-account-membership.md) | update | Updates an existing account membership in Outseta. |

### Crm Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Activity](actions/add-custom-activity.md) | create | Creates a custom activity in Outseta. |
| [List Activities](actions/list-activities.md) | read | Retrieves a list of activities from Outseta. |

### Crm Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Add Deal](actions/add-deal.md) | create | Creates a new deal in Outseta. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Outseta. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Outseta. |
| [List Deals](actions/list-deals.md) | read | Retrieves a list of deals from Outseta. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Outseta. |

### Crm Person

| Action | Operation | Description |
| --- | --- | --- |
| [Add Person](actions/add-person.md) | create | Creates a new person in Outseta. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from Outseta. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Outseta. |
| [Initiate Password Reset](actions/initiate-password-reset.md) | create | Initiates a password reset for a person in Outseta. |
| [List People](actions/list-people.md) | read | Retrieves a list of people from Outseta. |
| [Set Temporary Password](actions/set-temporary-password.md) | update | Sets a temporary password for a person in Outseta. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Outseta. |

