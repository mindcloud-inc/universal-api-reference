# <img src="https://images.mindcloud.co/apps/icons/973459ed-d7b9-4fc0-a5f8-ed14cbfe6e86-5_1775668424009.png" alt="UserVitals logo" width="28" height="28"> UserVitals: Universal API

Collect product feedback, manage idea backlogs, and share a public roadmap with launch updates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/userVitals/latest
- **Category:** Productivity / Project Management
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://roadmap.space/
- **Vendor API docs:** https://api.roadmap.space/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Roadmap](actions/get-roadmap.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userVitals/actions/get-roadmap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roadmapId": "string"
  }
}'
```

## Actions (23)

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Feedback To Existing Item](actions/attach-feedback-to-existing-item.md) | update | Attaches feedback to an existing idea or story. |
| [Convert Feedback To Idea](actions/convert-feedback-to-idea.md) | update | Converts a feedback item to an idea. |
| [Create Feedback](actions/create-feedback.md) | create | Creates a new feedback item in the roadmap API. |
| [Delete Feedback](actions/delete-feedback.md) | delete | Deletes a feedback item from the roadmap API. |
| [List Feedback](actions/list-feedback.md) | read | Retrieves feedback items for a roadmap from the roadmap API. |
| [Unlink Feedback](actions/unlink-feedback.md) | delete | Unlinks feedback from a parent idea or story. |
| [Update Feedback](actions/update-feedback.md) | update | Updates an existing feedback item in the roadmap API. |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Idea](actions/archive-idea.md) | delete | Archives an idea in the roadmap API. |
| [Create Idea](actions/create-idea.md) | create | Creates a new idea in the roadmap API. |
| [Get Widget Ideas](actions/get-widget-ideas.md) | read | Retrieves widget ideas for a roadmap from the roadmap API. |
| [List Ideas](actions/list-ideas.md) | read | Retrieves ideas for a roadmap from the roadmap API. |
| [Move Idea](actions/move-idea.md) | update | Moves an idea to another roadmap state. |
| [Update Idea](actions/update-idea.md) | update | Updates an existing idea in the roadmap API. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item by token from the roadmap API. |

### Roadmap

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roadmap](actions/get-roadmap.md) | read | Retrieves a roadmap by ID from the roadmap API. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Item To Story](actions/attach-item-to-story.md) | update | Attaches an idea or feedback item to a story. |
| [Create Story](actions/create-story.md) | create | Creates a new story in the roadmap API. |
| [Delete Story](actions/delete-story.md) | delete | Deletes a story from the roadmap API. |
| [List Stories](actions/list-stories.md) | read | Retrieves stories for a roadmap from the roadmap API. |
| [Update Story](actions/update-story.md) | update | Updates an existing story in the roadmap API. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Webhook](actions/cancel-webhook.md) | delete | Cancels a webhook in the roadmap API. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in the roadmap API. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from the roadmap API. |

