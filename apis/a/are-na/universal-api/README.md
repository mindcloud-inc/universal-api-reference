# <img src="https://images.mindcloud.co/apps/icons/favicon-www-are-na-48x48_1777381254683.png" alt="Are.na logo" width="28" height="28"> Are.na: Universal API

Are.na is a platform for collecting and connecting blocks of content in channels, with API access to users, channels, blocks, comments, connections, groups, and search.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/are-na/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.are.na
- **Vendor API docs:** https://www.are.na/developers/explore

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/are-na/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Are.na. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes an existing channel from Are.na. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Are.na. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Are.na. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Block Comment](actions/create-block-comment.md) | create | Creates a new comment on a block in Are.na. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Are.na. |
| [List Block Comments](actions/list-block-comments.md) | read | Retrieves comments for a block in Are.na. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create | Creates a new connection in Are.na. |
| [Delete Connection](actions/delete-connection.md) | delete | Deletes an existing connection from Are.na. |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection by ID from Are.na. |
| [List Block Connections](actions/list-block-connections.md) | read | Retrieves connections for a block in Are.na. |
| [List Channel Connections](actions/list-channel-connections.md) | read | Retrieves connections for a channel in Are.na. |
| [Move Connection](actions/move-connection.md) | update | Moves a connection within a channel in Are.na. |
| [Update Connection](actions/update-connection.md) | update | Updates an existing connection in Are.na. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload Presign URL](actions/create-upload-presign-url.md) | create | Creates a presigned upload URL in Are.na. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group profile from Are.na. |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves groups for a user in Are.na. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Block](actions/create-block.md) | create | Creates a new block in Are.na. |
| [Get Block](actions/get-block.md) | read | Retrieves a block by ID from Are.na. |
| [Get OpenAPI Specification](actions/get-open-api-specification.md) | read | Retrieves the OpenAPI specification from Are.na. |
| [List Channel Contents](actions/list-channel-contents.md) | read | Retrieves contents from a channel in Are.na. |
| [List Group Contents](actions/list-group-contents.md) | read | Retrieves contents created by a group in Are.na. |
| [List User Contents](actions/list-user-contents.md) | read | Retrieves contents created by a user in Are.na. |
| [Ping](actions/ping.md) | read | Retrieves API health status from Are.na. |
| [Search Are.na](actions/search-arena.md) | read | Finds blocks, channels, users, and groups in Are.na. |
| [Update Block](actions/update-block.md) | update | Updates an existing block in Are.na. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Are.na. |
| [Get User](actions/get-user.md) | read | Retrieves a user profile from Are.na. |
| [List Channel Followers](actions/list-channel-followers.md) | read | Retrieves followers for a channel in Are.na. |
| [List Group Followers](actions/list-group-followers.md) | read | Retrieves followers for a group in Are.na. |
| [List User Followers](actions/list-user-followers.md) | read | Retrieves followers for a user in Are.na. |
| [List User Following](actions/list-user-following.md) | read | Retrieves who a user follows in Are.na. |

