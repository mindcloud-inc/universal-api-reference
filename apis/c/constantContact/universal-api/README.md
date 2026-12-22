# <img src="https://images.mindcloud.co/apps/icons/constant-contact_1772638562291.png" alt="Constant Contact logo" width="28" height="28"> Constant Contact: Universal API

Create campaigns, grow contact lists, automate messages, and track marketing results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/constantContact/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.constantcontact.com
- **Vendor API docs:** https://developer.constantcontact.com/api_guide/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact Consent Counts](actions/get-contact-consent-counts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/get-contact-consent-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Constant Contact. |
| [Create or Update Contact](actions/create-or-update-contact.md) | create | Creates or updates a contact in Constant Contact. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Constant Contact. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Constant Contact. |
| [Get Contact Consent Counts](actions/get-contact-consent-counts.md) | read | Retrieves contact consent counts from Constant Contact. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from Constant Contact. |
| [Resubscribe Contact](actions/resubscribe-contact.md) | update | Resubscribes a contact in Constant Contact. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Constant Contact. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a contact list in Constant Contact. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes a contact list from Constant Contact. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Constant Contact. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Constant Contact. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates a contact list in Constant Contact. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Tag](actions/create-contact-tag.md) | create | Creates a contact tag in Constant Contact. |
| [Delete Contact Tag](actions/delete-contact-tag.md) | delete | Deletes a contact tag from Constant Contact. |
| [Get Contact Tag](actions/get-contact-tag.md) | read | Retrieves a contact tag from Constant Contact. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Constant Contact. |
| [Update Contact Tag](actions/update-contact-tag.md) | update | Renames a contact tag in Constant Contact. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Custom Field](actions/create-contact-custom-field.md) | create | Creates a contact custom field in Constant Contact. |
| [Delete Contact Custom Field](actions/delete-contact-custom-field.md) | delete | Deletes a contact custom field from Constant Contact. |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read | Retrieves contact custom fields from Constant Contact. |
| [Update Contact Custom Field](actions/update-contact-custom-field.md) | update | Updates a contact custom field in Constant Contact. |

### Email Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Campaign](actions/create-email-campaign.md) | create | Creates an email campaign in Constant Contact. |
| [Delete Email Campaign](actions/delete-email-campaign.md) | delete | Deletes an email campaign from Constant Contact. |
| [Get Email Campaign](actions/get-email-campaign.md) | read | Retrieves an email campaign from Constant Contact. |
| [List Email Campaigns](actions/list-email-campaigns.md) | read | Retrieves email campaigns from Constant Contact. |
| [Rename Email Campaign](actions/rename-email-campaign.md) | update | Renames an email campaign in Constant Contact. |

### Email Campaign Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Campaign Activity](actions/get-email-campaign-activity.md) | read | Retrieves an email campaign activity from Constant Contact. |

### Email Campaign Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Schedule Email Campaign Activity](actions/schedule-email-campaign-activity.md) | create | Schedules an email campaign activity in Constant Contact. |

### Email Campaign Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Campaign Summary Report](actions/get-email-campaign-summary-report.md) | read | Retrieves an email campaign summary report from Constant Contact. |

