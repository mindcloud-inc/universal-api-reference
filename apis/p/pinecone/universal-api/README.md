# <img src="https://images.mindcloud.co/apps/icons/icon-1_1774300624034.png" alt="Pinecone logo" width="28" height="28"> Pinecone: Universal API

Store, search, and manage vector indexes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinecone/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pinecone.io
- **Vendor API docs:** https://docs.pinecone.io/reference/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Describe Backup](actions/describe-backup.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-backup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "backupId": "bbe4c309-c63e-4770-8550-b18ee77b87bd"
  }
}'
```

## Actions (24)

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [List Index Backups](actions/list-index-backups.md) | read | Retrieves backups for a Pinecone index. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves collections for a Pinecone project. |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [List Imports](actions/list-imports.md) | read | Retrieves imports from a Pinecone index. |

### Index

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Index](actions/configure-index.md) | update | Updates an existing index in Pinecone. |
| [Create Index](actions/create-index.md) | create | Creates a new index in Pinecone. |
| [Create Index With Integrated Embedding](actions/create-index-with-integrated-embedding.md) | create | Creates an index with integrated embedding in Pinecone. |
| [Describe Index](actions/describe-index.md) | read | Retrieves details for an index from Pinecone. |
| [Get Index Stats](actions/get-index-stats.md) | read | Retrieves statistics for a Pinecone index. |
| [List Indexes](actions/list-indexes.md) | read | Retrieves indexes for a Pinecone project. |

### Namespace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Namespace](actions/create-namespace.md) | create | Creates a namespace in a Pinecone index. |
| [Delete Namespace](actions/delete-namespace.md) | delete | Deletes a namespace from a Pinecone index. |
| [Describe Namespace](actions/describe-namespace.md) | read | Retrieves details for a namespace from Pinecone. |
| [List Namespaces](actions/list-namespaces.md) | read | Retrieves namespaces from a Pinecone index. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Backup](actions/create-backup.md) | create | Creates a backup for a Pinecone index. |
| [Create Index From Backup](actions/create-index-from-backup.md) | create | Creates a Pinecone index from a backup. |
| [Delete Backup](actions/delete-backup.md) | delete | Deletes a backup from Pinecone. |
| [Describe Backup](actions/describe-backup.md) | read | Retrieves details for a backup from Pinecone. |
| [Describe Model](actions/describe-model.md) | read | Retrieves details for a Pinecone model. |
| [Describe Restore Job](actions/describe-restore-job.md) | read | Retrieves details for a restore job from Pinecone. |
| [Generate Vectors](actions/generate-vectors.md) | create | Generates vectors from input data in Pinecone. |
| [List Models](actions/list-models.md) | read | Retrieves available inference models from Pinecone. |
| [List Project Backups](actions/list-project-backups.md) | read | Retrieves backups for all indexes in Pinecone. |
| [List Restore Jobs](actions/list-restore-jobs.md) | read | Retrieves restore jobs for Pinecone backups. |
| [Rerank Results](actions/rerank-results.md) | create | Reranks search results with a Pinecone model. |

