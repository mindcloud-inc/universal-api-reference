# <img src="https://images.mindcloud.co/apps/icons/circle_1773159258284.png" alt="Circle logo" width="28" height="28"> Circle: Universal API

Manage Circle communities, members, spaces, posts, events, and access groups

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/circle/latest
- **Category:** Communication / Team Messaging
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://circle.so
- **Vendor API docs:** https://api.circle.so/apis/admin-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Basic Post](actions/get-basic-post.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circle/actions/get-basic-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (40)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Create Basic Post](actions/create-basic-post.md) | create | Creates a new basic post in Circle. |
| [Get Basic Post](actions/get-basic-post.md) | read | Retrieves basic post details from Circle by ID. |
| [List Basic Posts](actions/list-basic-posts.md) | read | Retrieves basic post records from Circle. |
| [Update Basic Post](actions/update-basic-post.md) | update | Updates an existing basic post in Circle. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in Circle. |
| [Get Space](actions/get-space.md) | read | Retrieves space details from Circle by ID. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves space records from your Circle community. |
| [Update Space](actions/update-space.md) | update | Updates an existing space in Circle. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Circle. |
| [Get Comment](actions/get-comment.md) | read | Retrieves comment details from Circle by ID. |
| [List Comments](actions/list-comments.md) | read | Retrieves comment records from your Circle community. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Profile Fields](actions/list-profile-fields.md) | read | Retrieves profile field records from Circle. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Circle. |
| [Get Event](actions/get-event.md) | read | Retrieves event details from Circle by ID. |
| [List Events](actions/list-events.md) | read | Retrieves event records from your Circle community. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Circle. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Group](actions/create-access-group.md) | create | Creates a new access group in Circle. |
| [List Access Groups](actions/list-access-groups.md) | read | Retrieves access group records from Circle. |
| [Update Access Group](actions/update-access-group.md) | update | Updates an existing access group in Circle. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add Space Member](actions/add-space-member.md) | create | Creates a new space membership in Circle. |
| [List Community Member Spaces](actions/list-community-member-spaces.md) | read | Retrieves community member space memberships from Circle. |
| [List Space Members](actions/list-space-members.md) | read | Retrieves space membership records from Circle. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Community Segment](actions/create-community-segment.md) | create | Creates a new community segment in Circle. |
| [List Community Segments](actions/list-community-segments.md) | read | Retrieves community segment records from Circle. |
| [Update Community Segment](actions/update-community-segment.md) | update | Updates an existing community segment in Circle. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member Tag](actions/create-member-tag.md) | create | Creates a new member tag in Circle. |
| [Get Member Tag](actions/get-member-tag.md) | read | Retrieves member tag details from Circle by ID. |
| [List Member Tags](actions/list-member-tags.md) | read | Retrieves member tag records from Circle. |
| [Update Member Tag](actions/update-member-tag.md) | update | Updates an existing member tag in Circle. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Community](actions/get-community.md) | read | Retrieves current community details from Circle. |
| [Update Community](actions/update-community.md) | update | Updates current community details in Circle. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topic](actions/create-topic.md) | create | Creates a new topic in Circle. |
| [Get Topic](actions/get-topic.md) | read | Retrieves topic details from Circle by ID. |
| [List Topics](actions/list-topics.md) | read | Retrieves topic records from your Circle community. |
| [Update Topic](actions/update-topic.md) | update | Updates an existing topic in Circle. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Community Member](actions/create-community-member.md) | create | Creates a new community member in Circle. |
| [Get Community Member](actions/get-community-member.md) | read | Retrieves community member details from Circle by ID. |
| [List Community Members](actions/list-community-members.md) | read | Retrieves community member records from Circle. |
| [Search Community Members](actions/search-community-members.md) | read | Finds community members in Circle by search query. |
| [Update Community Member](actions/update-community-member.md) | update | Updates an existing community member in Circle. |

