# <img src="https://images.mindcloud.co/apps/icons/id-ooc-iebj-t-logos_1777311700817.png" alt="Raklet logo" width="28" height="28"> Raklet: Universal API

Manage members, memberships, and community workflows in Raklet

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/raklet/latest
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.raklet.com/
- **Vendor API docs:** https://help.raklet.com/en/collections/13838830-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get organisation settings](actions/get-organisation-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raklet/actions/get-organisation-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create |  |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read |  |

### Contact Address

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Address](actions/add-contact-address.md) | create |  |
| [Delete Contact Address](actions/delete-contact-address.md) | delete |  |
| [Set Primary Contact Address](actions/set-primary-contact-address.md) | update |  |
| [Update Contact Address](actions/update-contact-address.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact Details](actions/get-contact-details.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Debt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Debt](actions/create-debt.md) | create |  |
| [Get Debt](actions/get-debt.md) | read |  |
| [List Debts](actions/list-debts.md) | read |  |

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Donation](actions/create-donation.md) | create |  |
| [Get Donation](actions/get-donation.md) | read |  |
| [List Donations](actions/list-donations.md) | read |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Email](actions/add-contact-email.md) | create |  |
| [Delete Contact Email](actions/delete-contact-email.md) | delete |  |
| [Set Primary Contact Email](actions/set-primary-contact-email.md) | update |  |
| [Update Contact Email](actions/update-contact-email.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Organisation Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get organisation settings](actions/get-organisation-settings.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [Get Payment](actions/get-payment.md) | read |  |
| [List Payments](actions/list-payments.md) | read |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Phone](actions/add-contact-phone.md) | create |  |
| [Delete Contact Phone](actions/delete-contact-phone.md) | delete |  |
| [Set Primary Contact Phone](actions/set-primary-contact-phone.md) | update |  |
| [Update Contact Phone](actions/update-contact-phone.md) | update |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create |  |
| [List Posts](actions/list-posts.md) | read |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Delete Subscription](actions/delete-subscription.md) | delete |  |
| [Get Subscription](actions/get-subscription.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

