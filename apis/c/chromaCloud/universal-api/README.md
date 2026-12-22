# <img src="https://images.mindcloud.co/apps/icons/chroma-cloud_1776198311701.png" alt="Chroma Cloud logo" width="28" height="28"> Chroma Cloud: Universal API

Chroma Cloud is a hosted vector database and search platform for storing collections, records, embeddings, and sync sources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chromaCloud/latest
- **Category:** IT Operations / Database
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trychroma.com
- **Vendor API docs:** https://docs.trychroma.com/cloud/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get user identity](actions/get-user-identity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/get-user-identity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Attached Function

| Action | Operation | Description |
| --- | --- | --- |
| [Attach function](actions/attach-function.md) | create | Attaches a function to a collection in Chroma Cloud. |
| [Detach function](actions/detach-function.md) | delete | Detaches a function from a collection in Chroma Cloud. |
| [Get attached function](actions/get-attached-function.md) | read | Retrieves an attached function from Chroma Cloud. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create collection](actions/create-collection.md) | create | Creates a collection in Chroma Cloud. |
| [Delete collection](actions/delete-collection.md) | delete | Deletes a collection from Chroma Cloud. |
| [Get collection](actions/get-collection.md) | read | Retrieves a collection from Chroma Cloud. |
| [Get collection by ID](actions/get-collection-by-id.md) | read | Retrieves a collection by ID from Chroma Cloud. |
| [Get number of collections](actions/get-number-of-collections.md) | read | Retrieves a collection count from Chroma Cloud. |
| [List collections](actions/list-collections.md) | read | Retrieves collections from Chroma Cloud. |
| [Update collection](actions/update-collection.md) | update | Updates a collection in Chroma Cloud. |

### Collection Fork

| Action | Operation | Description |
| --- | --- | --- |
| [Fork collection](actions/fork-collection.md) | create | Creates a fork of a collection in Chroma Cloud. |
| [Get fork count](actions/get-fork-count.md) | read | Retrieves a collection fork count from Chroma Cloud. |

### Collection Indexing

| Action | Operation | Description |
| --- | --- | --- |
| [Get indexing status](actions/get-indexing-status.md) | read | Retrieves collection indexing status from Chroma Cloud. |

### Collection Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query collection](actions/query-collection.md) | read | Queries a collection in Chroma Cloud. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create database](actions/create-database.md) | create | Creates a database in Chroma Cloud. |
| [Delete database](actions/delete-database.md) | delete | Deletes a database from Chroma Cloud. |
| [Get database](actions/get-database.md) | read | Retrieves a database from Chroma Cloud. |
| [List databases](actions/list-databases.md) | read | Retrieves databases from Chroma Cloud. |

### Invocation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel invocation](actions/cancel-invocation.md) | update | Cancels an invocation in Chroma Cloud. |
| [Create invocation](actions/create-invocation.md) | create | Creates an invocation in Chroma Cloud. |
| [Get invocation](actions/get-invocation.md) | read | Retrieves an invocation from Chroma Cloud. |
| [Get latest invocations by keys](actions/get-latest-invocations-by-keys.md) | read | Retrieves the latest invocations by key from Chroma Cloud. |
| [List invocations](actions/list-invocations.md) | read | Retrieves invocations from Chroma Cloud. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add records](actions/add-records.md) | create | Adds records to a collection in Chroma Cloud. |
| [Delete records](actions/delete-records.md) | delete | Deletes records from a collection in Chroma Cloud. |
| [Get number of records](actions/get-number-of-records.md) | read | Retrieves a collection record count from Chroma Cloud. |
| [Get records](actions/get-records.md) | read | Retrieves records from a collection in Chroma Cloud. |
| [Update records](actions/update-records.md) | update | Updates records in a collection in Chroma Cloud. |
| [Upsert records](actions/upsert-records.md) | update | Updates records in Chroma Cloud, or creates them if absent. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search records](actions/search-records.md) | read | Searches records in a collection in Chroma Cloud. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create source](actions/create-source.md) | create | Creates a source in Chroma Cloud. |
| [Delete source](actions/delete-source.md) | delete | Deletes a source from Chroma Cloud. |
| [Get source](actions/get-source.md) | read | Retrieves a source from Chroma Cloud. |
| [List sources](actions/list-sources.md) | read | Retrieves sources from Chroma Cloud. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get version](actions/get-version.md) | read | Retrieves the Chroma Cloud version. |
| [Pre-flight checks](actions/pre-flight-checks.md) | read | Retrieves pre-flight checks from Chroma Cloud. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Create tenant](actions/create-tenant.md) | create | Creates a tenant in Chroma Cloud. |
| [Get tenant](actions/get-tenant.md) | read | Retrieves a tenant from Chroma Cloud. |
| [Update tenant](actions/update-tenant.md) | update | Updates a tenant in Chroma Cloud. |

### User Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Get user identity](actions/get-user-identity.md) | read | Retrieves the current user identity from Chroma Cloud. |

