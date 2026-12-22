# <img src="https://images.mindcloud.co/apps/icons/stormboard_1775671722576.png" alt="Stormboard logo" width="28" height="28"> Stormboard: Universal API

Stormboard is a data-first collaborative workflow platform and digital whiteboard for turning collaboration into structured, actionable work.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stormboard/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stormboard.com
- **Vendor API docs:** https://api.stormboard.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Authentication](actions/check-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/check-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Access

| Action | Operation | Description |
| --- | --- | --- |
| [Get Storm Access](actions/get-storm-access.md) | read | Retrieves your access level for a Storm in Stormboard. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment on an idea in Stormboard. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments for an idea in Stormboard. |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Create Idea](actions/create-idea.md) | create | Creates an idea in Stormboard. |
| [Delete Idea](actions/delete-idea.md) | delete | Deletes an idea from Stormboard. |
| [Get Idea Data](actions/get-idea-data.md) | read | Retrieves idea data from Stormboard. |
| [List Storm Ideas](actions/list-storm-ideas.md) | read | Retrieves ideas from a Storm in Stormboard. |
| [Update Idea](actions/update-idea.md) | update | Updates an idea in Stormboard. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Storm Invite](actions/accept-storm-invite.md) | create | Accepts a Storm invite in Stormboard. |
| [Decline Storm Invite](actions/decline-storm-invite.md) | create | Declines a Storm invite in Stormboard. |
| [Invite Participants](actions/invite-participants.md) | create | Invites participants to a Storm in Stormboard. |
| [List Storm Invites](actions/list-storm-invites.md) | read | Retrieves your Storm invites from Stormboard. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Message](actions/create-chat-message.md) | create | Creates a chat message in Stormboard. |
| [List Chat Messages](actions/list-chat-messages.md) | read | Retrieves chat messages from a Storm in Stormboard. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [List Storm Participants](actions/list-storm-participants.md) | read | Retrieves participants from a Storm in Stormboard. |

### Storm

| Action | Operation | Description |
| --- | --- | --- |
| [Create Storm](actions/create-storm.md) | create | Creates a Storm in Stormboard. |
| [Get Storm Details](actions/get-storm-details.md) | read | Retrieves Storm details from Stormboard. |
| [Join Storm](actions/join-storm.md) | create | Joins a Storm in Stormboard. |
| [Leave Storm](actions/leave-storm.md) | create | Leaves a Storm in Stormboard. |
| [List Storms](actions/list-storms.md) | read | Retrieves your Storms from Stormboard. |
| [Update Storm](actions/update-storm.md) | update | Updates a Storm in Stormboard. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Update Idea Task](actions/update-idea-task.md) | update | Updates an idea task in Stormboard. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Check Authentication](actions/check-authentication.md) | read | Checks whether your Stormboard authentication token is valid. |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves your Stormboard user profile. |

