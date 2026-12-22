# <img src="https://images.mindcloud.co/apps/icons/sleekplan_1775657135118.png" alt="Sleekplan logo" width="28" height="28"> Sleekplan: Universal API

Collect feedback, manage roadmaps, publish changelogs, and track satisfaction

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sleekplan/latest
- **Category:** Support / Customer Success
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sleekplan.com/
- **Vendor API docs:** https://sleekplan.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Updates](actions/list-updates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sleekplan/actions/list-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (34)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Delete Comment](actions/delete-comment.md) | delete |  |
| [Get Comment](actions/get-comment.md) | read |  |
| [Like Comment](actions/like-comment.md) | create |  |
| [List Comments](actions/list-comments.md) | read |  |
| [Update Comment](actions/update-comment.md) | update |  |

### Intelligence Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Send Content to Intelligence Queue](actions/send-content-to-intelligence-queue.md) | create |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Notification Count](actions/get-unread-notification-count.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create |  |
| [Delete Post](actions/delete-post.md) | delete |  |
| [Get Post](actions/get-post.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |
| [Update Post](actions/update-post.md) | update |  |

### Post Meta

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Post Metadata](actions/delete-post-metadata.md) | delete |  |
| [Get Post Metadata](actions/get-post-metadata.md) | read |  |
| [Update Post Metadata](actions/update-post-metadata.md) | update |  |

### Promoter Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create NPS Response](actions/create-nps-response.md) | create |  |
| [List NPS Responses](actions/list-nps-responses.md) | read |  |

### Satisfaction Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Satisfaction Response](actions/create-satisfaction-response.md) | create |  |
| [Create Update Satisfaction Response](actions/create-update-satisfaction-response.md) | create |  |
| [List Satisfaction Responses](actions/list-satisfaction-responses.md) | read |  |
| [List Update Satisfaction Responses](actions/list-update-satisfaction-responses.md) | read |  |

### Update

| Action | Operation | Description |
| --- | --- | --- |
| [Create Update](actions/create-update.md) | create |  |
| [Delete Update](actions/delete-update.md) | delete |  |
| [Edit Update](actions/edit-update.md) | update |  |
| [Get Update](actions/get-update.md) | read |  |
| [List Updates](actions/list-updates.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

### Vote

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Vote](actions/create-or-update-vote.md) | update |  |
| [List Votes](actions/list-votes.md) | read |  |

