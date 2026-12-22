# <img src="https://images.mindcloud.co/apps/icons/loopedin-icon_1775682402109.png" alt="LoopedIn logo" width="28" height="28"> LoopedIn: Universal API

LoopedIn is product feedback and roadmap software for managing workspaces, roadmaps, roadmap cards, roadmap card features, updates, feedback boards, feedback, and ideas through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loopedIn/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://loopedin.io
- **Vendor API docs:** https://docs.loopedin.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from LoopedIn. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create | Creates a new feedback item in LoopedIn. |
| [Delete Feedback](actions/delete-feedback.md) | delete | Deletes an existing feedback item from LoopedIn. |
| [Get Feedback](actions/get-feedback.md) | read | Retrieves a feedback item from LoopedIn. |
| [List Feedback for Board](actions/list-feedback-for-board.md) | read | Retrieves feedback for a feedback board in LoopedIn. |
| [Update Feedback](actions/update-feedback.md) | update | Updates an existing feedback item in LoopedIn. |

### Feedback Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feedback Board](actions/get-feedback-board.md) | read | Retrieves a feedback board from LoopedIn. |
| [List Feedback Boards](actions/list-feedback-boards.md) | read | Retrieves feedback boards from LoopedIn. |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Create Idea](actions/create-idea.md) | create | Creates a new idea in LoopedIn. |
| [List Completed Ideas](actions/list-completed-ideas.md) | read | Retrieves completed ideas from LoopedIn. |
| [List Ideas](actions/list-ideas.md) | read | Retrieves ideas from LoopedIn. |
| [List Private Ideas](actions/list-private-ideas.md) | read | Retrieves private ideas from LoopedIn. |
| [List Public Ideas](actions/list-public-ideas.md) | read | Retrieves public ideas from LoopedIn. |

### Roadmap

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roadmap](actions/get-roadmap.md) | read | Retrieves a roadmap from LoopedIn. |
| [List Roadmaps](actions/list-roadmaps.md) | read | Retrieves roadmaps from LoopedIn. |

### Roadmap Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Roadmap Card](actions/create-roadmap-card.md) | create | Creates a new roadmap card in LoopedIn. |
| [Delete Roadmap Card](actions/delete-roadmap-card.md) | delete | Deletes an existing roadmap card from LoopedIn. |
| [Get Roadmap Card](actions/get-roadmap-card.md) | read | Retrieves a roadmap card from LoopedIn. |
| [List Completed Roadmap Cards](actions/list-completed-roadmap-cards.md) | read | Retrieves completed roadmap cards from LoopedIn. |
| [List Roadmap Cards](actions/list-roadmap-cards.md) | read | Retrieves roadmap cards from LoopedIn. |
| [Update Roadmap Card](actions/update-roadmap-card.md) | update | Updates an existing roadmap card in LoopedIn. |

### Update

| Action | Operation | Description |
| --- | --- | --- |
| [Create Update](actions/create-update.md) | create | Creates a new update in LoopedIn. |
| [Delete Update](actions/delete-update.md) | delete | Deletes an existing update from LoopedIn. |
| [Get Update](actions/get-update.md) | read | Retrieves an update from LoopedIn. |
| [List Updates](actions/list-updates.md) | read | Retrieves updates from LoopedIn. |
| [Update Update](actions/update-update.md) | update | Updates an existing update in LoopedIn. |

### Update Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe to Updates](actions/subscribe-to-updates.md) | create | Subscribes a user to updates in LoopedIn. |
| [Unsubscribe from Updates](actions/unsubscribe-from-updates.md) | delete | Unsubscribes a user from updates in LoopedIn. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from LoopedIn. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from LoopedIn. |

