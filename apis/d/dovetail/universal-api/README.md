# <img src="https://images.mindcloud.co/apps/icons/dovetail_1773756769774.png" alt="Dovetail logo" width="28" height="28"> Dovetail: Universal API

Manage projects, folders, and research data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dovetail/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dovetail.com
- **Vendor API docs:** https://developers.dovetail.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dovetail/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in your Dovetail workspace. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Dovetail. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Dovetail by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Dovetail workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Dovetail. |

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data](actions/create-data.md) | create | Creates a new data entry in Dovetail. |
| [Delete Data](actions/delete-data.md) | delete | Deletes an existing data entry from Dovetail. |
| [Get Data](actions/get-data.md) | read | Retrieves a data entry from Dovetail by ID. |
| [List Data](actions/list-data.md) | read | Retrieves data entries from your Dovetail workspace. |
| [Update Data](actions/update-data.md) | update | Updates an existing data entry in Dovetail. |

### Doc

| Action | Operation | Description |
| --- | --- | --- |
| [Create Doc](actions/create-doc.md) | create | Creates a new doc in your Dovetail workspace. |
| [Delete Doc](actions/delete-doc.md) | delete | Deletes an existing doc from Dovetail. |
| [Get Doc](actions/get-doc.md) | read | Retrieves a doc from Dovetail by ID. |
| [List Docs](actions/list-docs.md) | read | Retrieves docs from your Dovetail workspace. |
| [Update Doc](actions/update-doc.md) | update | Updates an existing doc in Dovetail. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in your Dovetail workspace. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Dovetail. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Dovetail by ID. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from your Dovetail workspace. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Dovetail. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in your Dovetail workspace. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Dovetail. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Dovetail by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Dovetail workspace. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Dovetail. |

