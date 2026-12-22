# <img src="https://images.mindcloud.co/apps/icons/milvus-vector-store_1775752012431.png" alt="Milvus Vector Store logo" width="28" height="28"> Milvus Vector Store: Universal API

Create databases, collections, indexes, partitions, aliases, users, and vector data operations in a Milvus-compatible Zilliz Cloud cluster.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/milvusVectorStore/latest
- **Category:** IT Operations / Database
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zilliz.com/cloud
- **Vendor API docs:** https://docs.zilliz.com/reference/restful/data-plane-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Databases](actions/list-databases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/milvusVectorStore/actions/list-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Alias](actions/alter-alias.md) | update | Updates an alias in Milvus Vector Store. |
| [Create Alias](actions/create-alias.md) | create | Creates an alias in Milvus Vector Store. |
| [Describe Alias](actions/describe-alias.md) | read | Retrieves alias details from Milvus Vector Store. |
| [Drop Alias](actions/drop-alias.md) | delete | Deletes an alias from Milvus Vector Store. |
| [List Aliases](actions/list-aliases.md) | read | Retrieves aliases from Milvus Vector Store. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Collection Properties](actions/alter-collection-properties.md) | update | Updates collection properties in Milvus Vector Store. |
| [Compact Collection](actions/compact-collection.md) | update | Compacts a collection in Milvus Vector Store. |
| [Create Collection](actions/create-collection.md) | create | Creates a collection in Milvus Vector Store. |
| [Describe Collection](actions/describe-collection.md) | read | Retrieves collection details from Milvus Vector Store. |
| [Drop Collection](actions/drop-collection.md) | delete | Deletes a collection from Milvus Vector Store. |
| [Drop Collection Properties](actions/drop-collection-properties.md) | update | Drops collection properties in Milvus Vector Store. |
| [Has Collection](actions/has-collection.md) | read | Checks whether a collection exists in Milvus Vector Store. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Milvus Vector Store. |
| [Load Collection](actions/load-collection.md) | update | Loads a collection in Milvus Vector Store. |
| [Release Collection](actions/release-collection.md) | update | Releases a collection from memory in Milvus Vector Store. |
| [Rename Collection](actions/rename-collection.md) | update | Renames a collection in Milvus Vector Store. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Database Properties](actions/alter-database-properties.md) | update | Updates database properties in Milvus Vector Store. |
| [Create Database](actions/create-database.md) | create | Creates a database in Milvus Vector Store. |
| [Describe Database](actions/describe-database.md) | read | Retrieves database details from Milvus Vector Store. |
| [Drop Database](actions/drop-database.md) | delete | Deletes a database from Milvus Vector Store. |
| [Drop Database Properties](actions/drop-database-properties.md) | update | Drops database properties in Milvus Vector Store. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from Milvus Vector Store. |

### Index

| Action | Operation | Description |
| --- | --- | --- |
| [Alter Index Properties](actions/alter-index-properties.md) | update | Updates index properties in Milvus Vector Store. |
| [Create Index](actions/create-index.md) | create | Creates an index in Milvus Vector Store. |
| [Describe Index](actions/describe-index.md) | read | Retrieves index details from Milvus Vector Store. |
| [Drop Index](actions/drop-index.md) | delete | Deletes an index from Milvus Vector Store. |
| [Drop Index Properties](actions/drop-index-properties.md) | update | Drops index properties in Milvus Vector Store. |
| [List Indexes](actions/list-indexes.md) | read | Retrieves indexes from Milvus Vector Store. |

### Partition

| Action | Operation | Description |
| --- | --- | --- |
| [Create Partition](actions/create-partition.md) | create | Creates a partition in Milvus Vector Store. |
| [Drop Partition](actions/drop-partition.md) | delete | Deletes a partition from Milvus Vector Store. |
| [Get Partition Statistics](actions/get-partition-statistics.md) | read | Retrieves partition statistics from Milvus Vector Store. |
| [Has Partition](actions/has-partition.md) | read | Checks whether a partition exists in Milvus Vector Store. |
| [List Partitions](actions/list-partitions.md) | read | Retrieves partitions from Milvus Vector Store. |

### Vector Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Vectors](actions/delete-vectors.md) | delete | Deletes vectors from Milvus Vector Store. |
| [Get Vectors](actions/get-vectors.md) | read | Retrieves vectors from Milvus Vector Store. |
| [Insert Vectors](actions/insert-vectors.md) | create | Inserts vectors into Milvus Vector Store. |
| [Query Vectors](actions/query-vectors.md) | read | Queries vectors in Milvus Vector Store. |
| [Upsert Vectors](actions/upsert-vectors.md) | update | Upserts vectors in Milvus Vector Store. |

### Vector Search

| Action | Operation | Description |
| --- | --- | --- |
| [Hybrid Search Vectors](actions/hybrid-search-vectors.md) | read | Runs a hybrid vector search in Milvus Vector Store. |
| [Search Vectors](actions/search-vectors.md) | read | Searches vectors in Milvus Vector Store. |

