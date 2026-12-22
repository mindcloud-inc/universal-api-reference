# <img src="https://images.mindcloud.co/apps/icons/datamerge_1781650430593.png" alt="DataMerge logo" width="28" height="28"> DataMerge: Universal API

DataMerge: Enrich companies, search contacts, and explore corporate hierarchies

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataMerge/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datamerge.ai
- **Vendor API docs:** https://api.datamerge.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits Balance](actions/get-credits-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMerge/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits Balance](actions/get-credits-balance.md) | read | Retrieves your current credit balance from DataMerge. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Companies](actions/enrich-companies.md) | create | Starts a DataMerge company enrichment job from one or more domains. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from DataMerge by DataMerge ID or record ID. |
| [Search Lookalike Companies](actions/search-lookalike-companies.md) | create |  |

### Company Enrichment Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Enrichment Status](actions/get-company-enrichment-status.md) | read | Retrieves a DataMerge company enrichment job status. |

### Company Hierarchy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Hierarchy](actions/get-company-hierarchy.md) | read | Retrieves a company hierarchy from DataMerge by DataMerge ID. |

### Company Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Webhook Example](actions/get-company-webhook-example.md) | read | Retrieves the company webhook payload example from DataMerge. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Contacts](actions/enrich-contacts.md) | create | Starts a DataMerge contact enrichment job. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from DataMerge by record ID. |
| [Search Contacts](actions/search-contacts.md) | create | Starts a DataMerge contact search by company and filters. |

### Contact Enrichment Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Enrichment Status](actions/get-contact-enrichment-status.md) | read | Retrieves a DataMerge contact enrichment job status. |

### Contact Search Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Search Status](actions/get-contact-search-status.md) | read | Retrieves a DataMerge contact search job status. |

### Contact Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Webhook Example](actions/get-contact-webhook-example.md) | read | Retrieves the contact webhook payload example from DataMerge. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Items to List](actions/add-items-to-list.md) | update | Adds companies or contacts to a DataMerge list. |
| [Create List](actions/create-list.md) | create | Creates a new company or contact list in DataMerge. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from DataMerge. |
| [Get Lists](actions/get-lists.md) | read | Retrieves company or contact lists from DataMerge. |

### List Item

| Action | Operation | Description |
| --- | --- | --- |
| [Move Item To Another List](actions/move-item-to-another-list.md) | update | Moves an item to another DataMerge list. |
| [Remove Item From List](actions/remove-item-from-list.md) | delete | Removes an item from a DataMerge list. |

### List Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Members](actions/get-list-members.md) | read | Retrieves items from a specific DataMerge list. |

### Lookalike Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lookalike Company Status](actions/get-lookalike-company-status.md) | read |  |

