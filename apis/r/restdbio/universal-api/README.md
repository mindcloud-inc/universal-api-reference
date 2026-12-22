# <img src="https://images.mindcloud.co/apps/icons/restdbio-logo-official_1775841986573.png" alt="Restdb.io logo" width="28" height="28"> Restdb.io: Universal API

Connects Restdb.io database APIs so MindCloud can work with collections, documents, metadata, media, mail, and authentication endpoints in a Restdb.io tenant.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/restdbio/latest
- **Category:** IT Operations / Database
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://restdb.io/
- **Vendor API docs:** https://restdb.io/media/restdb-cheat-sheet.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Database Metadata](actions/get-database-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restdbio/actions/get-database-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate JWT](actions/generate-jwt.md) | create | Generates a JWT token in Restdb.io. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Metadata](actions/get-collection-metadata.md) | read | Retrieves collection metadata from Restdb.io. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Logout User](actions/logout-user.md) | delete | Logs out a Restdb.io user and invalidates the token. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user information from Restdb.io. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Metadata](actions/get-database-metadata.md) | read | Retrieves database metadata from Restdb.io. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Aggregate Documents](actions/aggregate-documents.md) | read | Retrieves aggregated document results from Restdb.io. |
| [Bulk Create Documents](actions/bulk-create-documents.md) | create | Creates multiple documents in Restdb.io. |
| [Bulk Delete Documents](actions/bulk-delete-documents.md) | delete | Deletes multiple documents from Restdb.io by ID list. |
| [Count Documents](actions/count-documents.md) | read | Retrieves document counts from a Restdb.io collection. |
| [Create Child Document](actions/create-child-document.md) | create | Creates a child document in Restdb.io. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Restdb.io. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Restdb.io. |
| [Delete Documents By Query](actions/delete-documents-by-query.md) | delete | Deletes documents from Restdb.io by query. |
| [Get Child Document](actions/get-child-document.md) | read | Retrieves a child document from Restdb.io by ID. |
| [Get Child Documents](actions/get-child-documents.md) | read | Retrieves child documents from a Restdb.io record. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Restdb.io by ID. |
| [Get Document References](actions/get-document-references.md) | read | Retrieves records that reference a Restdb.io document. |
| [Group Documents](actions/group-documents.md) | read | Retrieves documents grouped by a Restdb.io field. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from a Restdb.io collection. |
| [List Documents Flattened](actions/list-documents-flattened.md) | read | Retrieves flattened reference URL fields from Restdb.io documents. |
| [List Documents With Children](actions/list-documents-with-children.md) | read | Retrieves documents with child records from Restdb.io. |
| [List Documents With Linked References](actions/list-documents-with-linked-references.md) | read | Retrieves documents with canonical reference URLs from Restdb.io. |
| [List Documents With Media Data](actions/list-documents-with-media-data.md) | read | Retrieves documents with media records from Restdb.io. |
| [List Documents With Meta Fields](actions/list-documents-with-meta-fields.md) | read | Retrieves documents with internal meta fields from Restdb.io. |
| [List Documents With Totals](actions/list-documents-with-totals.md) | read | Retrieves documents and totals from a Restdb.io collection. |
| [Patch Document](actions/patch-document.md) | update | Updates selected fields on a Restdb.io document. |
| [Replace Document](actions/replace-document.md) | update | Replaces an existing document in Restdb.io. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in Restdb.io by text search. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Sends an email through Restdb.io. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Media](actions/delete-media.md) | delete | Deletes media content from Restdb.io. |
| [Get Media Metadata](actions/get-media-metadata.md) | read | Retrieves media metadata from Restdb.io. |
| [Upload Media](actions/upload-media.md) | create | Uploads media files to Restdb.io. |

