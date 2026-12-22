# <img src="https://images.mindcloud.co/apps/icons/cloze_1773855475809.png" alt="Cloze logo" width="28" height="28"> Cloze: Universal API

Manage relationships, projects, content, and analytics in Cloze

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloze/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ai.cloze.com/
- **Vendor API docs:** https://developer.cloze.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloze/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Communication Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Communication Record](actions/add-communication-record.md) | create | Creates a communication record in Cloze. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a company in Cloze. |
| [Delete Company](actions/delete-company.md) | delete | Deletes a company from Cloze. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Cloze. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Cloze. |
| [Stream Companies Feed](actions/stream-companies-feed.md) | read | Retrieves the companies feed from Cloze. |
| [Update Company](actions/update-company.md) | update | Updates a company in Cloze. |

### Contact Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Segments](actions/list-contact-segments.md) | read | Retrieves contact segments from Cloze. |

### Contact Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List People And Company Contact Stages](actions/list-people-and-company-contact-stages.md) | read | Retrieves contact stages from Cloze. |

### Content Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Content Record](actions/add-content-record.md) | create | Creates a content record in Cloze. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Cloze. |

### Email Open

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Email Opens](actions/retrieve-email-opens.md) | read | Retrieves email opens from Cloze. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a person in Cloze. |
| [Delete Person](actions/delete-person.md) | delete | Deletes a person from Cloze. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Cloze. |
| [Search People](actions/search-people.md) | read | Finds people in Cloze. |
| [Stream People Feed](actions/stream-people-feed.md) | read | Retrieves the people feed from Cloze. |
| [Update Person](actions/update-person.md) | update | Updates a person in Cloze. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Cloze. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from Cloze. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Cloze. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Cloze. |
| [Stream Projects Feed](actions/stream-projects-feed.md) | read | Retrieves the projects feed from Cloze. |
| [Update Project](actions/update-project.md) | update | Updates a project in Cloze. |

### Project Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Segments](actions/list-project-segments.md) | read | Retrieves project segments from Cloze. |

### Project Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Stages](actions/list-project-stages.md) | read | Retrieves project stages from Cloze. |

### Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Steps](actions/list-steps.md) | read | Retrieves steps from Cloze. |

### To Do

| Action | Operation | Description |
| --- | --- | --- |
| [Create To Do](actions/create-to-do.md) | create | Creates a to-do in Cloze. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves a user profile from Cloze. |

### View Audience

| Action | Operation | Description |
| --- | --- | --- |
| [List Views And Audiences](actions/list-views-and-audiences.md) | read | Retrieves views and audiences from Cloze. |

