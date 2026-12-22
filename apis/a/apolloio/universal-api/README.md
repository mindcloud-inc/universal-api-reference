# <img src="https://images.mindcloud.co/apps/icons/apollo_1777386882721.png" alt="Apollo logo" width="28" height="28"> Apollo: Universal API

Apollo: Find prospects, enrich contacts, and automate sales outreach

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apolloio/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.apollo.io
- **Vendor API docs:** https://docs.apollo.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile Info](actions/get-user-profile-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/get-user-profile-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Accounts](actions/bulk-create-accounts.md) | create | Creates multiple new accounts in Apollo. |
| [Search for Accounts](actions/search-for-accounts.md) | read | Finds accounts in your Apollo account. |
| [View an Account](actions/view-an-account.md) | read | Retrieves an account record from Apollo. |

### Account Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Stages](actions/list-account-stages.md) | read |  |

### Contact Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Stages](actions/list-contact-stages.md) | read | Retrieves available contact stages from Apollo. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Contacts](actions/bulk-create-contacts.md) | create | Creates multiple new contacts in Apollo. |
| [Bulk Update Contacts](actions/bulk-update-contacts.md) | update | Updates multiple existing contacts in Apollo. |
| [Create a Contact](actions/create-a-contact.md) | create | Creates a new contact in Apollo. |
| [Search for Contacts](actions/search-for-contacts.md) | read | Finds contacts in your Apollo account. |
| [Update a Contact](actions/update-a-contact.md) | update | Updates an existing contact in Apollo. |
| [Update Contact Stage for Multiple Contacts](actions/update-contact-stage-for-multiple-contacts.md) | update | Updates contact stages for multiple contacts in Apollo. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Custom Field](actions/create-a-custom-field.md) | create | Creates a new custom field in Apollo. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inboxes](actions/get-a-list-of-email-accounts.md) | read | Retrieves information about the linked email inboxes that users (your teammates) use under the authenticated account. This endpoint returns… |

### Job Postings

| Action | Operation | Description |
| --- | --- | --- |
| [Organization Job Postings](actions/organization-job-postings.md) | read | Retrieves organization job postings from Apollo. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk People Enrichment](actions/bulk-people-enrichment.md) | read | Retrieves enriched data for up to 10 people from Apollo. |
| [People Enrichment](actions/people-enrichment.md) | read | Retrieves enriched data for a person from Apollo. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Records to a List](actions/add-records-to-a-list.md) | update |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lists and Tags](actions/get-a-list-of-all-lists-and-tags.md) | read | Retrieves information about all lists and tags in your Apollo account. This action can be used to check available lists before using the… |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Organization Enrichment](actions/bulk-organization-enrichment.md) | read | Retrieves enriched data for up to 10 organizations from Apollo. |
| [Get Complete Organization Info](actions/get-complete-organization-info.md) | read | Retrieves complete organization information from Apollo. |
| [Organization Enrichment](actions/organization-enrichment.md) | read | Retrieves enriched data for an organization from Apollo. |
| [Organization Search](actions/organization-search.md) | read | Finds organizations in Apollo by search criteria. |

### Outreach Email

| Action | Operation | Description |
| --- | --- | --- |
| [Search for Outreach Emails](actions/search-for-outreach-emails.md) | read | Finds outreach emails in your Apollo account. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [People API Search](actions/people-api-search.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile Info](actions/get-user-profile-info.md) | read | Retrieves the authorized user profile from Apollo. |

