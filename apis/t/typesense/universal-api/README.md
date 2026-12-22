# <img src="https://images.mindcloud.co/apps/icons/typesense-icon_1776796422589.png" alt="Typesense logo" width="28" height="28"> Typesense: Universal API

Manage Typesense collections, documents, searches, API keys, aliases, synonyms, curations, stopwords, analytics, and cluster operations through the Typesense Server API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typesense/latest
- **Category:** IT Operations / Database
- **Actions:** 89
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typesense.org/
- **Vendor API docs:** https://typesense.org/docs/30.0/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Health](actions/get-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/get-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (89)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Alias](actions/delete-alias.md) | delete | Deletes a collection alias from Typesense. |
| [Get Alias](actions/get-alias.md) | read | Retrieves a collection alias from Typesense. |
| [List Aliases](actions/list-aliases.md) | read | Retrieves all collection aliases from Typesense. |
| [Upsert Alias](actions/upsert-alias.md) | update | Creates or updates a collection alias in Typesense. |

### Analytics Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Analytics Event](actions/create-analytics-event.md) | create | Creates an analytics event in Typesense. |
| [Get Analytics Events](actions/get-analytics-events.md) | read | Retrieves recent analytics events from Typesense. |

### Analytics Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Analytics Rules](actions/create-analytics-rules.md) | create | Creates an analytics rule in Typesense. |
| [Delete Analytics Rule](actions/delete-analytics-rule.md) | delete | Deletes an analytics rule from Typesense. |
| [Get Analytics Rule](actions/get-analytics-rule.md) | read | Retrieves an analytics rule from Typesense. |
| [List Analytics Rules](actions/list-analytics-rules.md) | read | Retrieves all analytics rules from Typesense. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Typesense. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an API key from Typesense. |
| [Get API Key](actions/get-api-key.md) | read | Retrieves an API key from Typesense. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves all API keys from Typesense. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Collection](actions/clone-collection.md) | create | Creates a collection by cloning another in Typesense. |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Typesense. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes a specific collection from Typesense. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a specific collection from Typesense. |
| [List Collections](actions/list-collections.md) | read | Retrieves all available collections from Typesense. |
| [Update Collection Schema](actions/update-collection-schema.md) | update | Updates a collection schema in Typesense. |

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Configuration](actions/get-configuration.md) | read | Retrieves current cluster configuration from Typesense. |
| [Update Configuration](actions/update-configuration.md) | update | Updates the current configuration in Typesense. |

### Conversation Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Model](actions/create-conversation-model.md) | create | Creates a conversation model in Typesense. |
| [Delete Conversation Model](actions/delete-conversation-model.md) | delete | Deletes a conversation model from Typesense. |
| [Get Conversation Model](actions/get-conversation-model.md) | read | Retrieves a conversation model from Typesense. |
| [List Conversation Models](actions/list-conversation-models.md) | read | Retrieves all conversation models from Typesense. |
| [Update Conversation Model](actions/update-conversation-model.md) | update | Updates a conversation model in Typesense. |

### Conversation Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Conversation Multi Search](actions/conversation-multi-search.md) | read | Finds results in Typesense using conversational multi search. |

### Curation Item

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Curation Item](actions/delete-curation-item.md) | delete | Deletes a specific curation from Typesense. |
| [Get Curation Item](actions/get-curation-item.md) | read | Retrieves a curation from a Typesense curation set. |
| [List Curation Items](actions/list-curation-items.md) | read | Retrieves curations from a Typesense curation set. |
| [Upsert Curation Item](actions/upsert-curation-item.md) | update | Creates or updates a curation in Typesense. |

### Curation Set

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Curation Set](actions/delete-curation-set.md) | delete | Deletes a curation set from Typesense. |
| [Get Curation Set](actions/get-curation-set.md) | read | Retrieves a curation set from Typesense. |
| [List Curation Sets](actions/list-curation-sets.md) | read | Retrieves all curation sets from Typesense. |
| [Upsert Curation Set](actions/upsert-curation-set.md) | update | Creates or updates a curation set in Typesense. |

### Debug Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Debug Info](actions/get-debug-info.md) | read | Retrieves current debug information from Typesense. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Typesense. |
| [Delete All Documents](actions/delete-all-documents.md) | delete | Deletes all documents from a Typesense collection. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a specific document from Typesense. |
| [Delete Documents By Query](actions/delete-documents-by-query.md) | delete | Deletes matching documents from a Typesense collection. |
| [Get Document](actions/get-document.md) | read | Retrieves a specific document from Typesense. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Typesense. |
| [Update Documents By Query](actions/update-documents-by-query.md) | update | Updates matching documents in a Typesense collection. |
| [Upsert Document](actions/upsert-document.md) | update | Creates or updates a document in Typesense. |

### Document Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Documents](actions/export-documents.md) | read | Exports documents from a Typesense collection. |

### Document Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Documents](actions/import-documents.md) | create | Imports documents into a Typesense collection. |
| [Import Documents With Emplace](actions/import-documents-with-emplace.md) | update | Imports documents into Typesense using emplace mode. |
| [Import Documents With Update](actions/import-documents-with-update.md) | update | Imports documents into Typesense using update mode. |
| [Import Documents With Upsert](actions/import-documents-with-upsert.md) | update | Imports documents into Typesense using upsert mode. |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embeddings](actions/create-embeddings.md) | create | Creates new vector embeddings in Typesense. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health](actions/get-health.md) | read | Retrieves current cluster health from Typesense. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metrics](actions/get-metrics.md) | read | Retrieves current cluster metrics from Typesense. |

### Natural Language Search Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Natural Language Search Model](actions/create-natural-language-search-model.md) | create | Creates a natural language search model in Typesense. |
| [Delete Natural Language Search Model](actions/delete-natural-language-search-model.md) | delete | Deletes a natural language search model from Typesense. |
| [Get Natural Language Search Model](actions/get-natural-language-search-model.md) | read | Retrieves a natural language search model from Typesense. |
| [List Natural Language Search Models](actions/list-natural-language-search-models.md) | read | Retrieves natural language search models from Typesense. |
| [Update Natural Language Search Model](actions/update-natural-language-search-model.md) | update | Updates a natural language search model in Typesense. |

### Operation

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Cache](actions/clear-cache.md) | update | Clears the current server cache in Typesense. |
| [Compact Database](actions/compact-database.md) | update | Compacts the current database in Typesense. |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a backup snapshot in Typesense. |
| [Trigger Leader Election](actions/trigger-leader-election.md) | update | Triggers a leader election in Typesense. |

### Preset

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Preset](actions/delete-preset.md) | delete | Deletes a search preset from Typesense. |
| [Get Preset](actions/get-preset.md) | read | Retrieves a search preset from Typesense. |
| [List Presets](actions/list-presets.md) | read | Retrieves all search presets from Typesense. |
| [Upsert Preset](actions/upsert-preset.md) | update | Creates or updates a search preset in Typesense. |

### Schema Change

| Action | Operation | Description |
| --- | --- | --- |
| [List Schema Changes](actions/list-schema-changes.md) | read | Retrieves collection schema changes from Typesense. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Multi Search](actions/multi-search.md) | read | Finds results in Typesense across multiple searches. |
| [Natural Language Search Documents](actions/natural-language-search-documents.md) | read | Finds documents in Typesense using natural language search. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in Typesense by search query. |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats](actions/get-stats.md) | read | Retrieves current cluster stats from Typesense. |

### Stemming Dictionary

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Stemming Dictionary](actions/delete-stemming-dictionary.md) | delete | Deletes a stemming dictionary from Typesense. |
| [Get Stemming Dictionary](actions/get-stemming-dictionary.md) | read | Retrieves a stemming dictionary from Typesense. |
| [Import Stemming Dictionary](actions/import-stemming-dictionary.md) | create | Imports a stemming dictionary into Typesense. |
| [List Stemming Dictionaries](actions/list-stemming-dictionaries.md) | read | Retrieves all stemming dictionaries from Typesense. |

### Stopwords Set

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Stopwords Set](actions/delete-stopwords-set.md) | delete | Deletes a stopwords set from Typesense. |
| [Get Stopwords Set](actions/get-stopwords-set.md) | read | Retrieves a stopwords set from Typesense. |
| [List Stopwords Sets](actions/list-stopwords-sets.md) | read | Retrieves all stopwords sets from Typesense. |
| [Upsert Stopwords Set](actions/upsert-stopwords-set.md) | update | Creates or updates a stopwords set in Typesense. |

### Synonym Item

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Synonym Item](actions/delete-synonym-item.md) | delete | Deletes a specific synonym from Typesense. |
| [Get Synonym Item](actions/get-synonym-item.md) | read | Retrieves a synonym from a Typesense synonym set. |
| [List Synonym Items](actions/list-synonym-items.md) | read | Retrieves synonyms from a Typesense synonym set. |
| [Upsert Synonym Item](actions/upsert-synonym-item.md) | update | Creates or updates a synonym in Typesense. |

### Synonym Set

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Synonym Set](actions/delete-synonym-set.md) | delete | Deletes a synonym set from Typesense. |
| [Get Synonym Set](actions/get-synonym-set.md) | read | Retrieves a synonym set from Typesense. |
| [List Synonym Sets](actions/list-synonym-sets.md) | read | Retrieves all synonym sets from Typesense. |
| [Upsert Synonym Set](actions/upsert-synonym-set.md) | update | Creates or updates a synonym set in Typesense. |

### Vector Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Vector Search Documents](actions/vector-search-documents.md) | read | Finds documents in Typesense using vector search. |

### Voice Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Voice Multi Search](actions/voice-multi-search.md) | read | Finds results in Typesense using voice query search. |

