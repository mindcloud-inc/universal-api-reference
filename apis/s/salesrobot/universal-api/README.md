# <img src="https://images.mindcloud.co/apps/icons/favicon-documenter-getpostman-com-48x48_1775763570048.png" alt="Salesrobot logo" width="28" height="28"> Salesrobot: Universal API

Automate LinkedIn outreach, email campaigns, and lead follow-up

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesrobot/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salesrobot.co
- **Vendor API docs:** https://documenter.getpostman.com/view/10815846/2sB3BKE8Fb

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List LinkedIn Accounts](actions/list-linked-in-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/list-linked-in-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Ai Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Variable](actions/create-ai-variable.md) | create |  |
| [List AI Variables](actions/list-ai-variables.md) | read |  |

### Blacklist

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Blacklist From LinkedIn Account](actions/copy-blacklist-from-linked-in-account.md) | update |  |
| [Update Blacklist](actions/update-blacklist.md) | update |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign Sequence Steps](actions/add-campaign-sequence-steps.md) | update |  |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Pause Or Resume Campaign](actions/pause-or-resume-campaign.md) | update |  |
| [Start Campaign](actions/start-campaign.md) | update |  |
| [Update Campaign Configuration](actions/update-campaign-configuration.md) | update |  |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read |  |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Sync LinkedIn Inbox](actions/sync-linked-in-inbox.md) | update |  |

### Inbox Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Tag Chat](actions/tag-chat.md) | update |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Post LinkedIn Job](actions/post-linked-in-job.md) | create |  |

### Linkedin Account

| Action | Operation | Description |
| --- | --- | --- |
| [Check LinkedIn Email Availability](actions/check-linked-in-email-availability.md) | read |  |
| [Get LinkedIn Auth URL](actions/get-linked-in-auth-url.md) | create |  |
| [List LinkedIn Accounts](actions/list-linked-in-accounts.md) | read |  |
| [Update Daily Quotas](actions/update-daily-quotas.md) | update |  |
| [Update Pending Invite Settings](actions/update-pending-invite-settings.md) | update |  |

### Linkedin Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Posts](actions/get-linked-in-posts.md) | read |  |

### Linkedin Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Profile Data](actions/get-linked-in-profile-data.md) | read |  |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Add Single Prospect](actions/add-single-prospect.md) | create |  |
| [Delete Prospects](actions/delete-prospects.md) | delete |  |
| [Get Prospect Status](actions/get-prospect-status.md) | read |  |
| [Import Prospects From CSV](actions/import-prospects-from-csv.md) | create |  |
| [Import Prospects From LinkedIn URL](actions/import-prospects-from-linked-in-url.md) | create |  |
| [List Campaign Prospects](actions/list-campaign-prospects.md) | read |  |
| [Pause Prospect](actions/pause-prospect.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Update Schedule](actions/update-schedule.md) | update |  |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats Range](actions/get-stats-range.md) | read |  |

