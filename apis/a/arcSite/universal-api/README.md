# <img src="https://images.mindcloud.co/apps/icons/arcsite_1774625288000.png" alt="ArcSite logo" width="28" height="28"> ArcSite: Universal API

Create drawings, manage projects, and generate proposals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/arcSite/latest
- **Category:** Support / Field Service
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.arcsite.com
- **Vendor API docs:** https://dev.arcsite.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Proposal Templates](actions/list-proposal-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/list-proposal-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Export Proposal PDF](actions/export-proposal-pdf.md) | create | Exports a proposal PDF for an ArcSite drawing. |

### Drawing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drawing](actions/get-drawing.md) | read | Retrieves one drawing by ID from ArcSite. |
| [Import PDF to Project](actions/import-pdf-to-project.md) | create | Imports a PDF as drawings into an ArcSite project. |
| [List Project Drawings](actions/list-project-drawings.md) | read | Retrieves drawings for a specific ArcSite project. |

### Field Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drawing Field Data](actions/get-drawing-field-data.md) | read | Retrieves field data values from an ArcSite drawing. |

### Location Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drawing Location Photos](actions/get-drawing-location-photos.md) | read | Retrieves location photos for one ArcSite drawing. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drawing Payment](actions/get-drawing-payment.md) | read | Retrieves payment details for one ArcSite drawing. |
| [Get Proposal Payments](actions/get-proposal-payments.md) | read | Retrieves received payments for a specific ArcSite proposal. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves product records from your ArcSite organization. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Collaborators](actions/add-project-collaborators.md) | update | Adds collaborators to an existing ArcSite project. |
| [Archive Project](actions/archive-project.md) | update | Archives an existing project in ArcSite. |
| [Create Project](actions/create-project.md) | create | Creates a new project in ArcSite. |
| [Get Project](actions/get-project.md) | read | Retrieves one project by ID from ArcSite. |
| [List Projects](actions/list-projects.md) | read | Retrieves project records from your ArcSite organization. |
| [Remove Project Collaborators](actions/remove-project-collaborators.md) | update | Removes collaborators from an existing ArcSite project. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in ArcSite using search filters. |
| [Unarchive Project](actions/unarchive-project.md) | update | Unarchives an existing project in ArcSite. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in ArcSite. |

### Proposal

| Action | Operation | Description |
| --- | --- | --- |
| [List Proposals](actions/list-proposals.md) | read | Retrieves proposal records from your ArcSite organization. |

### Proposal Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Proposal Line Items](actions/get-proposal-line-items.md) | read | Retrieves proposal line items from an ArcSite drawing. |

### Proposal Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Proposal Templates](actions/list-proposal-templates.md) | read | Retrieves proposal templates from your ArcSite organization. |

### Takeoff Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Takeoff Line Items](actions/get-takeoff-line-items.md) | read | Retrieves takeoff line items from an ArcSite drawing. |

