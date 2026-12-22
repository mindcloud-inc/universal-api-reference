# <img src="https://images.mindcloud.co/apps/icons/vectara-icon_1775837982962.png" alt="Vectara logo" width="28" height="28"> Vectara: Universal API

Index knowledge, search data, and run grounded AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vectara/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vectara.com
- **Vendor API docs:** https://docs.vectara.com/docs/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Corpora](actions/list-corpora.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectara/actions/list-corpora/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | read | Creates a chat completion in Vectara. |

### Corpus

| Action | Operation | Description |
| --- | --- | --- |
| [Create Corpus](actions/create-corpus.md) | create | Creates a new corpus in Vectara. |
| [Delete Corpus](actions/delete-corpus.md) | delete | Deletes an existing corpus from Vectara. |
| [Get Corpus](actions/get-corpus.md) | read | Retrieves metadata for a specific corpus from Vectara. |
| [List Corpora](actions/list-corpora.md) | read | Retrieves a list of corpora from Vectara. |
| [Update Corpus](actions/update-corpus.md) | update | Updates an existing corpus in Vectara. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Document](actions/add-document.md) | create | Adds a document to a Vectara corpus for indexing. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from a specific Vectara corpus. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from a specific Vectara corpus. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from a specific Vectara corpus. |
| [Replace Document Metadata](actions/replace-document-metadata.md) | update | Replaces metadata for a document in a Vectara corpus. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in a specific Vectara corpus. |

### Encoder

| Action | Operation | Description |
| --- | --- | --- |
| [List Encoders](actions/list-encoders.md) | read | Retrieves the available encoders from Vectara. |

### Factual Consistency Evaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate Factual Consistency](actions/evaluate-factual-consistency.md) | read | Evaluates generated text for factual consistency in Vectara. |

### Generation Preset

| Action | Operation | Description |
| --- | --- | --- |
| [List Generation Presets](actions/list-generation-presets.md) | read | Retrieves available generation presets from Vectara. |

### Hallucination Correction

| Action | Operation | Description |
| --- | --- | --- |
| [Correct Hallucinations](actions/correct-hallucinations.md) | read | Corrects hallucinations in generated text with Vectara. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Retrieves background job records from Vectara. |

### Metadata Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Query Metadata](actions/query-metadata.md) | read | Queries metadata fields in a specific Vectara corpus. |

### Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced Single Corpus Query](actions/advanced-single-corpus-query.md) | read | Retrieves advanced query results from a specific Vectara corpus. |
| [Multi Corpora Query](actions/multi-corpora-query.md) | read | Retrieves query results across multiple Vectara corpora. |
| [Simple Single Corpus Query](actions/simple-single-corpus-query.md) | read | Retrieves query results from a specific Vectara corpus. |

### Reranker

| Action | Operation | Description |
| --- | --- | --- |
| [List Rerankers](actions/list-rerankers.md) | read | Retrieves the available rerankers from Vectara. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to a Vectara corpus for indexing. |

