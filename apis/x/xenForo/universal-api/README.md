# <img src="https://images.mindcloud.co/apps/icons/xenforo_1776713246396.png" alt="XenForo logo" width="28" height="28"> XenForo: Universal API

XenForo community forum API integration for reading and managing forums, threads, posts, users, alerts, and site metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xenForo/latest
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xenforo.com
- **Vendor API docs:** https://docs.xenforo.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site Info](actions/get-site-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert](actions/get-alert.md) | read | Retrieves the specified alert from XenForo. |
| [Get Alerts](actions/get-alerts.md) | read | Retrieves a list of user alerts from XenForo. |
| [Mark Alert](actions/mark-alert.md) | update | Updates an alert's read or viewed status in XenForo. |
| [Send Alert](actions/send-alert.md) | create | Sends an alert to a user in XenForo. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forum](actions/get-forum.md) | read | Retrieves the specified forum from XenForo. |
| [Mark Forum Read](actions/mark-forum-read.md) | update | Marks a forum as read in XenForo. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Thread Reply](actions/add-thread-reply.md) | create | Creates a reply post in XenForo. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from XenForo. |
| [Get Post](actions/get-post.md) | read | Retrieves the specified post from XenForo. |
| [Get Thread Posts](actions/get-thread-posts.md) | read | Retrieves posts from a thread in XenForo. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in XenForo. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flattened Node Tree](actions/get-flattened-node-tree.md) | read | Retrieves the flattened node tree from XenForo. |
| [Get Node](actions/get-node.md) | read | Retrieves the specified node from XenForo. |
| [Get Node Tree](actions/get-node-tree.md) | read | Retrieves the node tree from XenForo. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [React To Post](actions/react-to-post.md) | create | Creates a reaction on a post in XenForo. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Statistics](actions/get-site-statistics.md) | read | Retrieves public site statistics from XenForo. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create | Creates a new thread in XenForo. |
| [Get Forum Threads](actions/get-forum-threads.md) | read | Retrieves a page of forum threads from XenForo. |
| [Get Thread](actions/get-thread.md) | read | Retrieves the specified thread from XenForo. |
| [Get Threads](actions/get-threads.md) | read | Retrieves a list of threads from XenForo. |
| [Update Thread](actions/update-thread.md) | update | Updates an existing thread in XenForo. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from XenForo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the specified user from XenForo. |
| [Get Users](actions/get-users.md) | read | Retrieves a list of users from XenForo. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Info](actions/get-site-info.md) | read | Retrieves site and API information from XenForo. |

