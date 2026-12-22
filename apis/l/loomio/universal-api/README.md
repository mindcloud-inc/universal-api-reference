# <img src="https://images.mindcloud.co/apps/icons/loomio_1775166158898.png" alt="Loomio logo" width="28" height="28"> Loomio: Universal API

Loomio is a collaborative decision-making platform for discussions, polls, groups, documents, and governance workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loomio/latest
- **Category:** Productivity / Project Management
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loomio.com
- **Vendor API docs:** https://github.com/loomio/loomio/tree/master/app/controllers/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loomio/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Count Announcements](actions/count-announcements.md) | read | Counts announcements in Loomio. |
| [List Announcement History](actions/list-announcement-history.md) | read | Retrieves announcement history from Loomio. |
| [Search Announcements](actions/search-announcements.md) | read | Finds announcements in Loomio by search query. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Discussion Documents](actions/list-discussion-documents.md) | read | Retrieves documents from a Loomio discussion. |
| [List Group Documents](actions/list-group-documents.md) | read | Retrieves documents from a Loomio group. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email Exists](actions/check-email-exists.md) | read | Checks whether an email exists in Loomio. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Count Discussion Events](actions/count-discussion-events.md) | read | Counts discussion events in Loomio. |
| [List Discussion Events](actions/list-discussion-events.md) | read | Retrieves discussion events from Loomio. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Discussion Position Keys](actions/list-discussion-position-keys.md) | read | Retrieves discussion position keys from Loomio. |
| [List Discussion Timeline Events](actions/list-discussion-timeline-events.md) | read | Retrieves discussion timeline events from Loomio. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Loomio. |
| [List Group Subgroups](actions/list-group-subgroups.md) | read | Retrieves subgroups from a Loomio group. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Loomio. |
| [List Profile Groups](actions/list-profile-groups.md) | read | Retrieves profile groups from Loomio. |
| [Suggest Group Handle](actions/suggest-group-handle.md) | read | Retrieves a suggested group handle from Loomio. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Memberships](actions/list-group-memberships.md) | read | Retrieves group memberships from Loomio. |
| [List My Memberships](actions/list-my-memberships.md) | read | Retrieves your memberships from Loomio. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Loomio. |

### Proposals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll](actions/get-poll.md) | read | Retrieves a poll from Loomio. |
| [List Poll Receipts](actions/list-poll-receipts.md) | read | Retrieves poll receipts from Loomio. |
| [List Poll Voters](actions/list-poll-voters.md) | read | Retrieves poll voters from Loomio. |
| [List Polls](actions/list-polls.md) | read | Retrieves polls from Loomio. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Search Loomio](actions/search-loomio.md) | read | Finds results in Loomio by search query. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Reactions](actions/list-reactions.md) | read | Retrieves reactions from Loomio. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Count Explore Results](actions/count-explore-results.md) | read | Counts explore results in Loomio. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Loomio. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Browse Discussion Templates](actions/browse-discussion-templates.md) | read | Retrieves discussion templates from Loomio. |
| [Browse Poll Templates](actions/browse-poll-templates.md) | read | Retrieves poll templates from Loomio. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discussion](actions/get-discussion.md) | read | Retrieves a discussion from Loomio. |
| [List Direct Discussions](actions/list-direct-discussions.md) | read | Retrieves direct discussions from Loomio. |
| [List Discussions](actions/list-discussions.md) | read | Retrieves discussions from Loomio. |

### Timezone Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List All Time Zones](actions/list-all-time-zones.md) | read | Retrieves all time zones from Loomio. |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zones from Loomio. |

