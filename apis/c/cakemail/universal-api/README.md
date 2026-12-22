# <img src="https://images.mindcloud.co/apps/icons/favicon-cakemail-dev-48x48_1777919255236.png" alt="Cakemail logo" width="28" height="28"> Cakemail: Universal API

Cakemail is an email marketing and transactional email platform for managing audiences, campaigns, senders, forms, templates, reports, and email delivery through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cakemail/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cakemail.com
- **Vendor API docs:** https://cakemail.dev/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cakemail/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves the current account details from Cakemail. |

### Account Report

| Action | Operation | Description |
| --- | --- | --- |
| [Show My Account Report](actions/show-my-account-report.md) | read | Retrieves the current account report from Cakemail. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves all email campaigns from Cakemail. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in a Cakemail list. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from a Cakemail list. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from a Cakemail list. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Cakemail list. |
| [Tag Contact](actions/tag-contact.md) | update | Updates tags on a contact in Cakemail. |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update | Unsubscribes a contact from a Cakemail list. |
| [Untag Contact](actions/untag-contact.md) | update | Removes tags from a contact in Cakemail. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in a Cakemail list. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Tag](actions/create-contact-tag.md) | create | Creates a new contact tag in Cakemail. |
| [Delete Contact Tag](actions/delete-contact-tag.md) | delete | Deletes a contact tag from Cakemail. |
| [Edit Contact Tag](actions/edit-contact-tag.md) | update | Updates an existing contact tag in Cakemail. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves all contact tags from Cakemail. |
| [Show Contact Tag](actions/show-contact-tag.md) | read | Retrieves a contact tag from Cakemail. |

### Domain Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Domains](actions/validate-domains.md) | read | Validates the default sending domains in Cakemail. |

### Email Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [Show Email Activity Logs](actions/show-email-activity-logs.md) | read | Retrieves email activity logs from Cakemail. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Archive List](actions/archive-list.md) | delete | Archives an existing list in Cakemail. |
| [Create List](actions/create-list.md) | create | Creates a new list in Cakemail. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Cakemail by list ID. |
| [List Lists](actions/list-lists.md) | read | Retrieves all mailing lists from Cakemail. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Cakemail. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [List Senders](actions/list-senders.md) | read | Retrieves all sender identities from Cakemail. |

