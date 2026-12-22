# <img src="https://images.mindcloud.co/apps/icons/docuwriter_1775489524733.png" alt="DocuWriter.ai logo" width="28" height="28"> DocuWriter.ai: Universal API

AI documentation platform for generating code docs, tests, UML diagrams, API references, and managing documentation spaces with repository sync.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docuWriterai/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docuwriter.ai/
- **Vendor API docs:** https://docs.docuwriter.ai/docuwriterai-api-docs/92073

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spaces](actions/list-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Code Comments](actions/generate-code-comments.md) | create |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space Document](actions/create-space-document.md) | create |  |
| [Delete Space Document](actions/delete-space-document.md) | delete |  |
| [Get Space Document](actions/get-space-document.md) | read |  |
| [List Space Documents](actions/list-space-documents.md) | read |  |
| [Update Space Document](actions/update-space-document.md) | update |  |

### Documentation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Code Documentation](actions/generate-code-documentation.md) | create |  |
| [Generate Multi-File Documentation](actions/generate-multi-file-documentation.md) | create |  |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation](actions/get-generation.md) | read |  |
| [List Generations](actions/list-generations.md) | read |  |
| [List My Generations](actions/list-my-generations.md) | read |  |

### Optimization

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Code Optimization](actions/generate-code-optimization.md) | create |  |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List Repositories](actions/list-repositories.md) | read |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create |  |
| [Search Space](actions/search-space.md) | read |  |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Code Tests](actions/generate-code-tests.md) | create |  |

### Uml

| Action | Operation | Description |
| --- | --- | --- |
| [Generate UML Diagram](actions/generate-uml-diagram.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User Info](actions/get-user-info.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read |  |

