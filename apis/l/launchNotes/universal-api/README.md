# <img src="https://images.mindcloud.co/apps/icons/launch-notes_1775054514431.png" alt="LaunchNotes logo" width="28" height="28"> LaunchNotes: Universal API

Manage announcements, feedback, ideas, stages, and work items in LaunchNotes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/launchNotes/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.launchnotes.com
- **Vendor API docs:** https://developer.launchnotes.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Viewer](actions/get-viewer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-viewer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Announcement Digest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Announcement Digest](actions/get-announcement-digest.md) | read |  |

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Announcement](actions/archive-announcement.md) | update |  |
| [Copy Announcement To Project](actions/copy-announcement-to-project.md) | create |  |
| [Create AI Announcement](actions/create-ai-announcement.md) | create |  |
| [Create Announcement](actions/create-announcement.md) | create |  |
| [Duplicate Announcement](actions/duplicate-announcement.md) | create |  |
| [Get Announcement](actions/get-announcement.md) | read |  |
| [Publish Announcement](actions/publish-announcement.md) | update |  |
| [Schedule Announcement](actions/schedule-announcement.md) | update |  |
| [Unarchive Announcement](actions/unarchive-announcement.md) | update |  |
| [Unpublish Announcement](actions/unpublish-announcement.md) | update |  |
| [Unschedule Announcement](actions/unschedule-announcement.md) | update |  |
| [Update Announcement](actions/update-announcement.md) | update |  |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Feedback](actions/archive-feedback.md) | update |  |
| [Create Feedback](actions/create-feedback.md) | create |  |
| [Get Feedback](actions/get-feedback.md) | read |  |
| [Unarchive Feedback](actions/unarchive-feedback.md) | update |  |
| [Update Feedback](actions/update-feedback.md) | update |  |

### Feedback Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Feedback](actions/import-feedback.md) | create |  |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Ideas](actions/archive-ideas.md) | update |  |
| [Create Idea](actions/create-idea.md) | create |  |
| [Get Idea](actions/get-idea.md) | read |  |
| [Toggle Published Idea](actions/toggle-published-idea.md) | update |  |
| [Unarchive Ideas](actions/unarchive-ideas.md) | update |  |
| [Update Idea](actions/update-idea.md) | update |  |

### Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node](actions/get-node.md) | read |  |
| [List Nodes](actions/list-nodes.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Project](actions/search-project.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read |  |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stage](actions/create-stage.md) | create |  |
| [Update Stage](actions/update-stage.md) | update |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Viewer](actions/get-viewer.md) | read |  |

### Work Item

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Work Item](actions/archive-work-item.md) | update |  |
| [Create Work Item](actions/create-work-item.md) | create |  |
| [Get Work Item](actions/get-work-item.md) | read |  |
| [Promote Idea](actions/promote-idea.md) | create |  |
| [Publish Work Item](actions/publish-work-item.md) | update |  |
| [Update Work Item](actions/update-work-item.md) | update |  |

