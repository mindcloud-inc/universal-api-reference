# <img src="https://images.mindcloud.co/apps/icons/images-17_1776088062442.png" alt="Affinda logo" width="28" height="28"> Affinda: Universal API

Extract structured data from documents and manage Affinda workspaces, document types, documents, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/affinda/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.affinda.com/
- **Vendor API docs:** https://docs.affinda.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific annotation](actions/get-annotation.md) | read | Retrieves a specific annotation from Affinda. |
| [Get list of all annotations](actions/list-annotations.md) | read | Retrieves annotations for an Affinda document. |

### Data Source Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific data source value](actions/get-data-source-value.md) | read | Retrieves a specific Affinda mapping data source value. |
| [List values for a data source](actions/list-data-source-values.md) | read | Retrieves values from an Affinda mapping data source. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific data source](actions/get-data-source.md) | read | Retrieves a specific mapping data source from Affinda. |
| [List data sources](actions/list-data-sources.md) | read | Retrieves custom mapping data sources from Affinda. |

### Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get a document type](actions/get-document-type.md) | read | Retrieves a specific document type from Affinda. |
| [List document types](actions/list-document-types.md) | read | Retrieves accessible document types from Affinda. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific document](actions/get-document.md) | read | Retrieves a specific document from Affinda. |
| [Get redacted document](actions/get-redacted-document.md) | read | Retrieves a redacted document from Affinda. |
| [Get list of all documents](actions/list-documents.md) | read | Retrieves accessible document summaries from Affinda. |

### Extractor

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific extractor](actions/get-extractor.md) | read | Retrieves a specific extractor from Affinda. |
| [Get list of all extractors](actions/list-extractors.md) | read | Retrieves all accessible extractors from Affinda. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List occupation groups](actions/list-occupation-groups.md) | read | Retrieves searchable occupation groups from Affinda. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Get list of all invitations](actions/list-invitations.md) | read | Retrieves all accessible invitations from Affinda. |

### Json Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Generate JSON schema from a document type](actions/get-document-type-json-schema.md) | read | Retrieves a JSON schema for an Affinda document type. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific workspace membership](actions/get-workspace-membership.md) | read | Retrieves a specific workspace membership from Affinda. |
| [Get list of all workspace memberships](actions/list-workspace-memberships.md) | read | Retrieves all workspace memberships from Affinda. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get detail of an organization](actions/get-organization.md) | read | Retrieves a specific organization from Affinda. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves all accessible organizations from Affinda. |

### Pydantic Model

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Pydantic models from a document type](actions/get-document-type-pydantic-models.md) | read | Retrieves Pydantic models for an Affinda document type. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific tag](actions/get-tag.md) | read | Retrieves a specific tag from Affinda. |
| [Get list of all tags](actions/list-tags.md) | read | Retrieves all accessible tags from Affinda. |

### Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific validation result](actions/get-validation-result.md) | read | Retrieves a specific validation result from Affinda. |
| [Get list of all validation results](actions/list-validation-results.md) | read | Retrieves validation results for an Affinda document. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific resthook subscription](actions/get-webhook.md) | read | Retrieves a specific resthook subscription from Affinda. |
| [Get list of all resthook subscriptions](actions/list-webhooks.md) | read | Retrieves all resthook subscriptions from Affinda. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific workspace](actions/get-workspace.md) | read | Retrieves a specific workspace from Affinda. |
| [Get usage by workspace](actions/get-workspace-usage.md) | read | Retrieves monthly credits usage for an Affinda workspace. |
| [Get list of all workspaces](actions/list-workspaces.md) | read | Retrieves all accessible workspaces from Affinda. |

