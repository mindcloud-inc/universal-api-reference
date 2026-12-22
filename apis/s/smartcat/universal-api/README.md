# <img src="https://images.mindcloud.co/apps/icons/samrtcat_1774968716840.png" alt="Smartcat logo" width="28" height="28"> Smartcat: Universal API

Create, manage, and translate multilingual content and localization projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartcat/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smartcat.com
- **Vendor API docs:** https://developers.smartcat.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List MT Engines](actions/list-mt-engines.md) | read | Retrieves MT engines available for the Smartcat account. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from the current Smartcat account. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Smartcat. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Smartcat. |
| [Get Project](actions/get-project.md) | read | Retrieves project details from the Smartcat account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from the current Smartcat account. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Smartcat. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates available in the Smartcat workspace. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Document](actions/add-project-document.md) | create | Adds a document to a Smartcat project. |
| [Create Translation Memory](actions/create-translation-memory.md) | create | Creates a new translation memory in Smartcat. |
| [Delete Documents](actions/delete-documents.md) | delete | Deletes documents from the current Smartcat account. |
| [Delete Translation Memory](actions/delete-translation-memory.md) | delete | Deletes a translation memory from Smartcat. |
| [Download Document Export](actions/download-document-export.md) | read | Retrieves document export results from Smartcat. |
| [Get Default Glossary](actions/get-default-glossary.md) | read | Retrieves the default glossary from the Smartcat account. |
| [Get Document](actions/get-document.md) | read | Retrieves document details from the Smartcat account. |
| [Get Document Statistics](actions/get-document-statistics.md) | read | Retrieves document statistics from the Smartcat account. |
| [Get Glossary Import Task Status](actions/get-glossary-import-task-status.md) | read | Retrieves glossary import task status from Smartcat. |
| [Get Translation Memory](actions/get-translation-memory.md) | read | Retrieves translation memory details from Smartcat. |
| [Import Glossary](actions/import-glossary.md) | create | Creates a glossary import task in Smartcat. |
| [List Glossaries](actions/list-glossaries.md) | read | Retrieves glossaries from the current Smartcat account. |
| [List Translation Memories](actions/list-translation-memories.md) | read | Retrieves translation memories from the current Smartcat account. |
| [Request Document Export](actions/request-document-export.md) | create | Creates a document export task in Smartcat. |
| [Request Glossary Export](actions/request-glossary-export.md) | create | Creates a glossary export task in Smartcat. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Smartcat. |

