# <img src="https://images.mindcloud.co/apps/icons/chroma-vector-store_1775857142401.png" alt="Chroma Vector Store logo" width="28" height="28"> Chroma Vector Store: Universal API

Chroma Cloud vector database for managing tenants, databases, collections, and vector records for AI retrieval workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chromaVectorStore/latest
- **Category:** IT Operations / Database
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.trychroma.com
- **Vendor API docs:** https://docs.trychroma.com/reference/chroma-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Identity](actions/get-user-identity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-user-identity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Chroma. |
| [Fork Collection](actions/fork-collection.md) | create | Creates a fork of an existing collection in Chroma. |
| [Get Records](actions/get-records.md) | read | Retrieves collection records from Chroma by ID or metadata filter. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Chroma. |
| [List Databases](actions/list-databases.md) | read | Retrieves tenant database records from Chroma. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves tenant source records from Chroma. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Heartbeat](actions/heartbeat.md) | read | Retrieves the current nanosecond timestamp from Chroma. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tenant](actions/create-tenant.md) | create | Creates a new tenant in Chroma. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Identity](actions/get-user-identity.md) | read | Retrieves user identity details from Chroma. |

