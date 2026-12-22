# <img src="https://images.mindcloud.co/apps/icons/instant-card_1774899862041.png" alt="InstantCard logo" width="28" height="28"> InstantCard: Universal API

Create, print, and manage ID cards and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instantCard/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://instantcard.net/
- **Vendor API docs:** https://instantcard.net/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Add Funds

| Action | Operation | Description |
| --- | --- | --- |
| [Add Funds](actions/add-funds.md) | create | Adds funds to an InstantCard organization balance. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create | Creates a new address in InstantCard. |
| [Delete Address](actions/delete-address.md) | delete | Deletes an existing address from InstantCard. |
| [Get Address](actions/get-address.md) | read | Retrieves an address from InstantCard by ID. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves all saved addresses from InstantCard. |
| [Update Address](actions/update-address.md) | update | Updates an existing address in InstantCard. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from InstantCard. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new draft card in InstantCard. |
| [Finalize Card](actions/finalize-card.md) | update | Updates an existing card in InstantCard by finalizing it. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from InstantCard by ID. |
| [List Cards](actions/list-cards.md) | read | Retrieves all organization cards from InstantCard. |
| [Search Cards](actions/search-cards.md) | read | Finds cards in InstantCard by search terms. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in InstantCard. |

### Card Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Card](actions/preview-card.md) | read | Retrieves a card preview from InstantCard. |

### Card Print History

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Print History](actions/list-card-print-history.md) | read | Retrieves print history for a card in InstantCard. |

### Card Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Templates](actions/list-card-templates.md) | read | Retrieves available card templates from InstantCard. |

### Card Template Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Template Fields](actions/get-card-template-fields.md) | read | Retrieves card template fields from InstantCard. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in InstantCard. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from InstantCard. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from InstantCard by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all organization contacts from InstantCard. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in InstantCard. |

### Financial Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial Transactions](actions/list-financial-transactions.md) | read | Retrieves all financial transactions from InstantCard. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Check Print Job Balance](actions/check-print-job-balance.md) | read | Retrieves whether an InstantCard print job is covered by available funds. |
| [Get Print Job](actions/get-print-job.md) | read | Retrieves a print job from InstantCard by ID. |
| [Get Print Job Charge Details](actions/get-print-job-charge-details.md) | read | Retrieves submitted print job charge details from InstantCard. |
| [List Print Jobs](actions/list-print-jobs.md) | read | Retrieves a list of print jobs from InstantCard. |
| [Remove Card From Print Job](actions/remove-card-from-print-job.md) | update | Updates an existing print job in InstantCard by removing a card. |
| [Submit Print Job](actions/submit-print-job.md) | update | Updates an existing print job in InstantCard by submitting it. |
| [Update Print Job](actions/update-print-job.md) | update | Updates an existing print job in InstantCard. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from InstantCard by ID. |

### Organization Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Balance](actions/get-organization-balance.md) | read | Retrieves an organization's current balance from InstantCard. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate User](actions/authenticate-user.md) | read | Retrieves an authentication token from InstantCard by user credentials. |

### Print Job

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cards To Print Job](actions/add-cards-to-print-job.md) | update | Updates an existing print job in InstantCard by adding cards. |
| [Create Print Job](actions/create-print-job.md) | create | Creates a new print job in InstantCard. |

### Shipping Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Providers](actions/list-shipping-providers.md) | read | Retrieves available shipping providers from InstantCard. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves the authenticated user profile from InstantCard. |

