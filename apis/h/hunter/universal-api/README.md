# <img src="https://images.mindcloud.co/apps/icons/hunter_1773439476020.png" alt="Hunter logo" width="28" height="28"> Hunter: Universal API

Find emails, verify contacts, enrich companies, and manage leads

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hunter/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hunter.io
- **Vendor API docs:** https://hunter.io/api-documentation/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add Sequence Recipient](actions/add-sequence-recipient.md) | create |  |
| [Cancel Scheduled Sequence Emails](actions/cancel-scheduled-sequence-emails.md) | update |  |
| [List Sequence Recipients](actions/list-sequence-recipients.md) | read |  |
| [List Sequences](actions/list-sequences.md) | read |  |
| [Start Sequence](actions/start-sequence.md) | update |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Companies](actions/discover-companies.md) | read |  |
| [Enrich Company](actions/enrich-company.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Person](actions/enrich-person.md) | read |  |
| [Get Combined Enrichment](actions/get-combined-enrichment.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Attribute](actions/create-custom-attribute.md) | create |  |
| [Delete Custom Attribute](actions/delete-custom-attribute.md) | delete |  |
| [Get Custom Attribute](actions/get-custom-attribute.md) | read |  |
| [List Custom Attributes](actions/list-custom-attributes.md) | read |  |
| [Update Custom Attribute](actions/update-custom-attribute.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Count Domain Emails](actions/count-domain-emails.md) | read |  |
| [Find Email](actions/find-email.md) | read |  |
| [Search Domain Emails](actions/search-domain-emails.md) | read |  |
| [Verify Email](actions/verify-email.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create |  |
| [Delete Lead](actions/delete-lead.md) | delete |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Lead](actions/update-lead.md) | update |  |
| [Upsert Lead](actions/upsert-lead.md) | update |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leads List](actions/create-leads-list.md) | create |  |
| [Delete Leads List](actions/delete-leads-list.md) | delete |  |
| [Get Leads List](actions/get-leads-list.md) | read |  |
| [List Leads Lists](actions/list-leads-lists.md) | read |  |
| [Update Leads List](actions/update-leads-list.md) | update |  |

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read |  |

