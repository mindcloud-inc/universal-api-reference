# <img src="https://images.mindcloud.co/apps/icons/active-campaign-logo_1772729882616.png" alt="ActiveCampaign logo" width="28" height="28"> ActiveCampaign: Universal API

Manage contacts, automate campaigns, track deals, and grow customer relationships.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activeCampaign/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.activecampaign.com
- **Vendor API docs:** https://developers.activecampaign.com/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeCampaign/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in ActiveCampaign. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from ActiveCampaign. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from ActiveCampaign. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in ActiveCampaign. |

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from ActiveCampaign. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ActiveCampaign. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from ActiveCampaign. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from ActiveCampaign. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from ActiveCampaign. |
| [Sync Contact](actions/sync-contact.md) | create | Finds a contact in ActiveCampaign, or creates one if no match is found. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ActiveCampaign. |

### Contact Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Automation](actions/add-contact-to-automation.md) | create | Adds a contact to an automation in ActiveCampaign. |
| [List Contact Automations](actions/list-contact-automations.md) | read | Retrieves contact automations from ActiveCampaign. |
| [Remove Contact From Automation](actions/remove-contact-from-automation.md) | delete | Removes a contact from an automation in ActiveCampaign. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Update Contact List Status](actions/update-contact-list-status.md) | update | Updates a contact's list status in ActiveCampaign. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Contact](actions/add-tag-to-contact.md) | create | Adds a tag to a contact in ActiveCampaign. |
| [Remove Tag From Contact](actions/remove-tag-from-contact.md) | delete | Removes a tag from a contact in ActiveCampaign. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in ActiveCampaign. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from ActiveCampaign. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from ActiveCampaign. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from ActiveCampaign. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in ActiveCampaign. |

### Deal Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Deal Stages](actions/list-deal-stages.md) | read | Retrieves deal stages from ActiveCampaign. |

### Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field Value](actions/create-custom-field-value.md) | create | Creates a custom field value in ActiveCampaign. |
| [List Custom Field Values](actions/list-custom-field-values.md) | read | Retrieves custom field values from ActiveCampaign. |
| [Update Custom Field Value For Contact](actions/update-custom-field-value-for-contact.md) | update | Updates a contact custom field value in ActiveCampaign. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in ActiveCampaign. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from ActiveCampaign. |
| [Get List](actions/get-list.md) | read | Retrieves a list from ActiveCampaign. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from ActiveCampaign. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from ActiveCampaign. |

