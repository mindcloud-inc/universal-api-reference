# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon_1774885031284.png" alt="Superthread logo" width="28" height="28"> Superthread: Universal API

Project management for engineering and product teams with spaces, boards, pages, notes, comments, projects, and sprints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superthread/latest
- **Category:** Productivity / Project Management
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://superthread.com
- **Vendor API docs:** https://superthread.com/docs/api-docs/auth

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Account](actions/get-my-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superthread/actions/get-my-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Account](actions/get-my-account.md) | read |  |
| [Update My Account](actions/update-my-account.md) | update |  |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | create |  |
| [Get Board](actions/get-board.md) | read |  |
| [List Boards](actions/list-boards.md) | read |  |
| [Update Board](actions/update-board.md) | update |  |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Card](actions/archive-card.md) | update |  |
| [Create Card](actions/create-card.md) | create |  |
| [Get Card](actions/get-card.md) | read |  |
| [Replace Card Description](actions/replace-card-description.md) | update |  |
| [Update Card Property](actions/update-card-property.md) | update |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Get Comment](actions/get-comment.md) | read |  |
| [List Comments for a Resource](actions/list-comments-for-a-resource.md) | read |  |
| [Reply to Comment](actions/reply-to-comment.md) | create |  |

### Comment Reply

| Action | Operation | Description |
| --- | --- | --- |
| [List Replies to a Comment](actions/list-replies-to-a-comment.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Update List](actions/update-list.md) | update |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create |  |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |
| [Replace Page Content](actions/replace-page-content.md) | update |  |
| [Update Page Property](actions/update-page-property.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Project](actions/archive-project.md) | update |  |
| [Create Project](actions/create-project.md) | create |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Results](actions/search-results.md) | read |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Add Member to Space](actions/add-member-to-space.md) | update |  |
| [Create Space](actions/create-space.md) | create |  |
| [Get Space](actions/get-space.md) | read |  |
| [List Spaces](actions/list-spaces.md) | read |  |
| [Update Space](actions/update-space.md) | update |  |

### Sprint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sprint](actions/create-sprint.md) | create |  |
| [Get Sprint](actions/get-sprint.md) | read |  |
| [List Sprints](actions/list-sprints.md) | read |  |

### Sprint Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sprint Settings](actions/get-sprint-settings.md) | read |  |

