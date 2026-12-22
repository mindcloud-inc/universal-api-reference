# <img src="https://images.mindcloud.co/apps/icons/algolia_1776096766566.png" alt="Algolia logo" width="28" height="28"> Algolia: Universal API

Manage Algolia indices, records, search settings, and API keys.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/algolia/latest
- **Category:** IT Operations / Database
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.algolia.com
- **Vendor API docs:** https://www.algolia.com/doc/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API keys](actions/list-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create an API Key](actions/create-an-api-key.md) | create | Creates a new API key in Algolia. |
| [Delete an API Key](actions/delete-an-api-key.md) | delete | Deletes an API key from Algolia. |
| [List API keys](actions/list-api-keys.md) | read | Retrieves all API keys from Algolia. |
| [Restore an API Key](actions/restore-an-api-key.md) | create | Restores a deleted API key in Algolia. |
| [Retrieve API Key Permissions](actions/retrieve-api-key-permissions.md) | read | Retrieves API key permissions and restrictions from Algolia. |
| [Update an API Key](actions/update-an-api-key.md) | update | Updates an existing API key in Algolia. |

### Facet Value

| Action | Operation | Description |
| --- | --- | --- |
| [Search for Facet Values](actions/search-for-facet-values.md) | read | Searches facet values in an Algolia index. |

### Index

| Action | Operation | Description |
| --- | --- | --- |
| [Copy or Move an Index](actions/copy-or-move-an-index.md) | update | Copies or moves an Algolia index. |
| [Delete an Index](actions/delete-an-index.md) | delete | Deletes an existing index from Algolia. |
| [List Indices](actions/list-indices.md) | read | Retrieves all indices in the Algolia application. |
| [Retrieve Index Settings](actions/retrieve-index-settings.md) | read | Retrieves all index settings from Algolia. |
| [Update Index Settings](actions/update-index-settings.md) | update | Updates existing index settings in Algolia. |

### Log Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Log Entries](actions/retrieve-log-entries.md) | read | Retrieves log entries from the Algolia application. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add a New Record](actions/add-a-new-record.md) | create | Creates a new record in an Algolia index. |
| [Add or Replace a Record](actions/add-or-replace-a-record.md) | update | Adds or replaces a record in Algolia. |
| [Add or Update Attributes](actions/add-or-update-attributes.md) | update | Adds or updates record attributes in Algolia. |
| [Batch Indexing Operations on Multiple Indices](actions/batch-indexing-operations-on-multiple-indices.md) | create | Runs batch indexing operations on multiple Algolia indices. |
| [Batch Indexing Operations on One Index](actions/batch-indexing-operations-on-one-index.md) | create | Runs batch indexing operations on one Algolia index. |
| [Browse for Records](actions/browse-for-records.md) | read | Browses records in an Algolia index. |
| [Delete a Record](actions/delete-a-record.md) | delete | Deletes a record from an Algolia index. |
| [Delete All Records from an Index](actions/delete-all-records-from-an-index.md) | delete | Deletes all records from an Algolia index. |
| [Delete Records Matching a Filter](actions/delete-records-matching-a-filter.md) | delete | Deletes records matching a filter in Algolia. |
| [Retrieve a Record](actions/retrieve-a-record.md) | read | Retrieves a record from an Algolia index. |
| [Retrieve Records](actions/retrieve-records.md) | read | Retrieves records from one or more Algolia indices. |
| [Search an Index](actions/search-an-index.md) | read | Searches one Algolia index for matching records. |
| [Search Multiple Indices](actions/search-multiple-indices.md) | read | Searches multiple Algolia indices in one request. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Replace a Rule](actions/create-or-replace-a-rule.md) | create | Creates or replaces a rule in Algolia. |
| [Create or Update Rules](actions/create-or-update-rules.md) | create | Creates or updates multiple rules in Algolia. |
| [Delete a Rule](actions/delete-a-rule.md) | delete | Deletes an existing rule from Algolia. |
| [Delete All Rules](actions/delete-all-rules.md) | delete | Deletes all rules from an Algolia index. |
| [Retrieve a Rule](actions/retrieve-a-rule.md) | read | Retrieves an existing rule from Algolia. |
| [Search for Rules](actions/search-for-rules.md) | read | Searches for rules in an Algolia index. |

### Synonym

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Replace a Synonym](actions/create-or-replace-a-synonym.md) | create | Creates or replaces a synonym in Algolia. |
| [Create or Replace Synonyms](actions/create-or-replace-synonyms.md) | create | Creates or replaces multiple synonyms in Algolia. |
| [Delete a Synonym](actions/delete-a-synonym.md) | delete | Deletes an existing synonym from Algolia. |
| [Delete All Synonyms](actions/delete-all-synonyms.md) | delete | Deletes all synonyms from an Algolia index. |
| [Retrieve a Synonym](actions/retrieve-a-synonym.md) | read | Retrieves an existing synonym from Algolia. |
| [Search for Synonyms](actions/search-for-synonyms.md) | read | Searches for synonyms in an Algolia index. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Check Application Task Status](actions/check-application-task-status.md) | read | Retrieves an application task status from Algolia. |
| [Check Task Status](actions/check-task-status.md) | read | Retrieves a task status from Algolia. |

