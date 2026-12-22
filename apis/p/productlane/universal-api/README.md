# <img src="https://images.mindcloud.co/apps/icons/productlane_1777045502147.png" alt="Productlane logo" width="28" height="28"> Productlane: Universal API

Manage feedback, projects, and changelogs in Productlane

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productlane/latest
- **Category:** Support / Customer Success
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://productlane.com
- **Vendor API docs:** https://productlane.com/docs/integrations/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productlane/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Changelog

| Action | Operation | Description |
| --- | --- | --- |
| [Create Changelog](actions/create-changelog.md) | create | Creates a new changelog in Productlane. |
| [Delete Changelog](actions/delete-changelog.md) | delete | Deletes an existing changelog from Productlane. |
| [Get Changelog](actions/get-changelog.md) | read | Retrieves a changelog from your Productlane workspace. |
| [List Changelogs](actions/list-changelogs.md) | read | Retrieves changelogs from your Productlane workspace. |
| [Update Changelog](actions/update-changelog.md) | update | Updates an existing changelog in Productlane. |

### Changelog Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Changelog Tags](actions/list-changelog-tags.md) | read | Retrieves changelog tags from your Productlane workspace. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Productlane. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Productlane. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from your Productlane workspace. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from your Productlane workspace. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Productlane. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Productlane. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Productlane. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from your Productlane workspace. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Productlane workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Productlane. |

### Doc Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Doc Article](actions/create-doc-article.md) | create | Creates a help center article in Productlane. |
| [Delete Doc Article](actions/delete-doc-article.md) | delete | Deletes a help center article from Productlane. |
| [Get Doc Article](actions/get-doc-article.md) | read | Retrieves a help center article from Productlane. |
| [List Doc Articles](actions/list-doc-articles.md) | read | Retrieves help center articles from Productlane. |
| [Move Articles To Group](actions/move-articles-to-group.md) | update | Moves help center articles to a Productlane doc group. |
| [Update Doc Article](actions/update-doc-article.md) | update | Updates a help center article in Productlane. |

### Doc Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Doc Group](actions/create-doc-group.md) | create | Creates a doc group in your Productlane help center. |
| [Delete Doc Group](actions/delete-doc-group.md) | delete | Deletes a doc group from your Productlane help center. |
| [Update Doc Group](actions/update-doc-group.md) | update | Updates a doc group in your Productlane help center. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from a Productlane portal. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues from a Productlane portal. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves workspace members from your Productlane workspace. |

### Member Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Invite User](actions/invite-user.md) | create | Invites a user to your Productlane workspace. |

### Member Role

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Role](actions/update-user-role.md) | update | Updates a user's role in Productlane. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Creates a message in a Productlane thread. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from a Productlane portal. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Productlane portal. |

### Project Upvote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upvotes](actions/get-upvotes.md) | read | Retrieves project upvotes from the Productlane portal. |
| [Upvote Project](actions/upvote-project.md) | create | Creates a project upvote in the Productlane portal. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create | Creates a new thread in Productlane. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a thread from your Productlane workspace. |
| [List Threads](actions/list-threads.md) | read | Retrieves threads from your Productlane workspace. |
| [Update Thread](actions/update-thread.md) | update | Updates an existing thread in Productlane. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from your Productlane account. |

