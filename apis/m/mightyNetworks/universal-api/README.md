# <img src="https://images.mindcloud.co/apps/icons/mighty-networks_1773085714746.png" alt="Mighty Networks logo" width="28" height="28"> Mighty Networks: Universal API

Manage Mighty Networks members, spaces, posts, comments, plans, and events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mightyNetworks/latest
- **Category:** Marketing / Social Media
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mightynetworks.com
- **Vendor API docs:** https://docs.mightynetworks.com/admin-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  }
}'
```

## Actions (29)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post Comment](actions/create-post-comment.md) | create | Creates a comment on a post in Mighty Networks. |
| [Delete Post Comment](actions/delete-post-comment.md) | delete | Deletes a comment from a post in Mighty Networks. |
| [List Post Comments](actions/list-post-comments.md) | read | Retrieves comments for a Mighty Networks post. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Comment](actions/get-post-comment.md) | read | Retrieves a comment from a Mighty Networks post. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Mighty Networks. |
| [List Events](actions/list-events.md) | read | Retrieves events from a Mighty Networks network. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Mighty Networks. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Mighty Networks. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Space](actions/delete-space.md) | delete | Deletes an existing space from Mighty Networks. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Space Member](actions/add-space-member.md) | create | Adds a member to a space in Mighty Networks. |
| [Get Network Member](actions/get-network-member.md) | read | Retrieves a network member from Mighty Networks. |
| [Get Network Member by Email](actions/get-network-member-by-email.md) | read | Finds a network member in Mighty Networks by email address. |
| [List Network Members](actions/list-network-members.md) | read | Retrieves members from the current Mighty Networks network. |
| [List Space Members](actions/list-space-members.md) | read | Retrieves members from a space in Mighty Networks. |
| [Remove Space Member](actions/remove-space-member.md) | delete | Removes a member from a space in Mighty Networks. |
| [Update Network Member](actions/update-network-member.md) | update | Updates a member's role in Mighty Networks. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post or article from Mighty Networks. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves a plan from Mighty Networks. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from a Mighty Networks network. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Mighty Networks with optional notifications. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from Mighty Networks. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from a Mighty Networks network. |
| [Update Post](actions/update-post.md) | update | Updates an existing post or article in Mighty Networks. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in Mighty Networks. |
| [Get Space](actions/get-space.md) | read | Retrieves a space from Mighty Networks. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from a Mighty Networks network. |
| [Update Space](actions/update-space.md) | update | Updates an existing space in Mighty Networks. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Plan](actions/archive-plan.md) | delete | Archives a plan in Mighty Networks, canceling subscriptions and revoking access. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Mighty Networks. |

