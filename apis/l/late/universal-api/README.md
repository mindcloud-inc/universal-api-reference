# <img src="https://images.mindcloud.co/apps/icons/late_1774377959341.png" alt="Late logo" width="28" height="28"> Late: Universal API

Schedule posts, connect accounts, and manage social conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/late/latest
- **Category:** Marketing / Social Media
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zernio.com
- **Vendor API docs:** https://docs.zernio.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage Stats](actions/get-usage-stats.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/late/actions/get-usage-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Check Accounts Health](actions/check-accounts-health.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |

### Accountgroup

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Groups](actions/list-account-groups.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create |  |
| [Delete Post](actions/delete-post.md) | delete |  |
| [Get Post](actions/get-post.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |
| [Update Post](actions/update-post.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create |  |
| [Delete Profile](actions/delete-profile.md) | delete |  |
| [Get Profile](actions/get-profile.md) | read |  |
| [List Profiles](actions/list-profiles.md) | read |  |
| [Update Profile](actions/update-profile.md) | update |  |

### Queueschedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Queue Schedule](actions/create-queue-schedule.md) | create |  |
| [Delete Queue Schedule](actions/delete-queue-schedule.md) | delete |  |
| [Get Next Queue Slot](actions/get-next-queue-slot.md) | read |  |
| [List Queue Schedules](actions/list-queue-schedules.md) | read |  |
| [Preview Queue Slots](actions/preview-queue-slots.md) | read |  |
| [Update Queue Schedule](actions/update-queue-schedule.md) | update |  |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage Stats](actions/get-usage-stats.md) | read |  |

