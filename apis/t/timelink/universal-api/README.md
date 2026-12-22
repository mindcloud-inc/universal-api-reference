# <img src="https://images.mindcloud.co/apps/icons/id-ko3fn-nul-logos_1774979647081.jpeg" alt="Timelink logo" width="28" height="28"> Timelink: Universal API

Time tracking software for managing time entries, clients, projects, services, and users across Timelink's desktop, mobile, and web experiences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timelink/latest
- **Category:** Productivity / Project Management
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timelink.io
- **Vendor API docs:** https://api.timelink.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelink/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in the Timelink workspace. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Timelink. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from the Timelink workspace. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from the Timelink workspace. |
| [Search Clients](actions/search-clients.md) | read | Finds clients in the Timelink workspace. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Timelink. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from the Timelink workspace. |
| [Update Company Settings](actions/update-company-settings.md) | update | Updates company settings in the Timelink workspace. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Client by External ID](actions/delete-client-by-external-id.md) | delete | Deletes an existing client from Timelink by external ID. |
| [Update Client by External ID](actions/update-client-by-external-id.md) | update | Updates an existing client in Timelink by external ID. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in the Timelink workspace. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Timelink. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from the Timelink workspace. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from the Timelink workspace. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in the Timelink workspace. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Timelink. |
| [Update Project by External ID](actions/update-project-by-external-id.md) | update | Updates an existing project in Timelink by external ID. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a service in the Timelink workspace. |
| [Delete Service](actions/delete-service.md) | delete | Deletes an existing service from Timelink. |
| [Get Service](actions/get-service.md) | read | Retrieves a service from the Timelink workspace. |
| [List Services](actions/list-services.md) | read | Retrieves services from the Timelink workspace. |
| [Search Services](actions/search-services.md) | read | Finds services in the Timelink workspace. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in Timelink. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a time entry in Timelink. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Timelink. |
| [Delete Time Entry by External ID](actions/delete-time-entry-by-external-id.md) | delete | Deletes an existing time entry from Timelink by external ID. |
| [Export Time Entries](actions/export-time-entries.md) | read | Exports time entries from the Timelink workspace. |
| [Get Required Time Entry Fields](actions/get-required-time-entry-fields.md) | read | Retrieves required time entry fields from Timelink. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Timelink. |
| [Get Time Entry by External ID](actions/get-time-entry-by-external-id.md) | read | Finds a time entry in Timelink by external ID. |
| [List Active Time Entries](actions/list-active-time-entries.md) | read | Retrieves active time entries from Timelink. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from the Timelink workspace. |
| [List Time Entry Conflicts](actions/list-time-entry-conflicts.md) | read | Retrieves time entry conflicts from Timelink. |
| [Search Time Entries](actions/search-time-entries.md) | read | Finds time entries in the Timelink workspace. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Timelink. |
| [Update Time Entry by External ID](actions/update-time-entry-by-external-id.md) | update | Updates an existing time entry in Timelink by external ID. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in the Timelink workspace. |
| [Get User](actions/get-user.md) | read | Retrieves a user from the Timelink workspace. |
| [List Users](actions/list-users.md) | read | Retrieves users from the Timelink workspace. |

