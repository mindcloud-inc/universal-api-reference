# <img src="https://images.mindcloud.co/apps/icons/email-octopus_1773241658748.png" alt="EmailOctopus logo" width="28" height="28"> EmailOctopus: Universal API

Manage email lists, contacts, and campaigns in EmailOctopus

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailOctopus/latest
- **Category:** Communication / Email Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emailoctopus.com/
- **Vendor API docs:** https://emailoctopus.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailOctopus/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from EmailOctopus by ID. |
| [Get Campaign Report: Bounced](actions/get-campaign-report-bounced.md) | read | Retrieves the bounced report for an EmailOctopus campaign. |
| [Get Campaign Report: Clicked](actions/get-campaign-report-clicked.md) | read | Retrieves the clicked report for an EmailOctopus campaign. |
| [Get Campaign Report: Links](actions/get-campaign-report-links.md) | read | Retrieves the links report for an EmailOctopus campaign. |
| [Get Campaign Report: Not Clicked](actions/get-campaign-report-not-clicked.md) | read | Retrieves the not-clicked report for an EmailOctopus campaign. |
| [Get Campaign Report: Opened](actions/get-campaign-report-opened.md) | read | Retrieves the opened report for an EmailOctopus campaign. |
| [Get Campaign Report: Sent](actions/get-campaign-report-sent.md) | read | Retrieves the sent report for an EmailOctopus campaign. |
| [Get Campaign Report: Summary](actions/get-campaign-report-summary.md) | read | Retrieves the summary report for an EmailOctopus campaign. |
| [Get Campaign Report: Unsubscribed](actions/get-campaign-report-unsubscribed.md) | read | Retrieves the unsubscribed report for an EmailOctopus campaign. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from EmailOctopus. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in an EmailOctopus list. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from an EmailOctopus list. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from EmailOctopus by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from an EmailOctopus list. |
| [List Contacts by Tag](actions/list-contacts-by-tag.md) | read | Retrieves contacts from an EmailOctopus list by tag. |
| [List Subscribed Contacts](actions/list-subscribed-contacts.md) | read | Retrieves subscribed contacts from an EmailOctopus list. |
| [List Unsubscribed Contacts](actions/list-unsubscribed-contacts.md) | read | Retrieves unsubscribed contacts from an EmailOctopus list. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in an EmailOctopus list. |
| [Update Multiple Contacts](actions/update-multiple-contacts.md) | update | Updates multiple contacts in an EmailOctopus list. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from EmailOctopus. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in EmailOctopus. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from EmailOctopus. |
| [Get List](actions/get-list.md) | read | Retrieves a list from EmailOctopus by ID. |
| [Update List](actions/update-list.md) | update | Updates an existing list in EmailOctopus. |

