# <img src="https://images.mindcloud.co/apps/icons/sunwise_1775766899484.png" alt="Sunwise logo" width="28" height="28"> Sunwise: Universal API

Sunwise API wrapper for solar project, proposal, and reporting workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sunwise/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sunwise.io/
- **Vendor API docs:** https://production.sunwise.ai/boty/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sunwise/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates or updates a contact in Sunwise. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Sunwise. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Sunwise. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Sunwise by search term. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Sunwise. |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Favorite Commercial Offer](actions/get-favorite-commercial-offer.md) | read | Retrieves a project's favorite commercial offer in Sunwise. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Projects No Files](actions/bulk-create-projects-no-files.md) | create | Creates multiple projects without files in Sunwise. |
| [Bulk Create Projects With Files](actions/bulk-create-projects-with-files.md) | create | Creates multiple projects from uploaded files in Sunwise. |
| [Contact Projects](actions/contact-projects.md) | read | Retrieves projects for a contact in Sunwise. |
| [Create Project Without Consumption](actions/create-project-without-consumption.md) | create | Creates a new project without consumption data in Sunwise. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Sunwise. |
| [Group Files](actions/group-files.md) | update | Groups project files for bulk creation in Sunwise. |
| [Project Search](actions/project-search.md) | read | Finds projects in Sunwise by search term. |
| [Recent Projects](actions/recent-projects.md) | read | Retrieves recent projects from Sunwise. |

### Proposals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proposal In Project](actions/create-proposal-in-project.md) | create | Creates a new proposal in a Sunwise project. |
| [Download Proposals Csv](actions/download-proposals-csv.md) | read | Retrieves a proposal CSV export from Sunwise. |
| [Get Proposal](actions/get-proposal.md) | read | Retrieves a proposal from Sunwise. |
| [Proposal Search](actions/proposal-search.md) | read | Finds proposals in Sunwise by search term. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a new report in Sunwise. |
| [Download Report Csv](actions/download-report-csv.md) | read | Retrieves a report CSV export from Sunwise. |
| [Get Active Report](actions/get-active-report.md) | read | Retrieves an active report from Sunwise. |
| [Get Active Reports](actions/get-active-reports.md) | read | Retrieves active reports from Sunwise. |
| [Search Reports](actions/search-reports.md) | read | Finds reports in Sunwise by search term. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Health](actions/health.md) | read | Retrieves service health from Sunwise. |

