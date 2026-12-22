# <img src="https://images.mindcloud.co/apps/icons/smart-reach_1774299766469.png" alt="SmartReach logo" width="28" height="28"> SmartReach: Universal API

SmartReach is an all-in-one cold outreach and sales engagement platform for email, LinkedIn, calling, and multichannel prospect workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartReach/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smartreach.io
- **Vendor API docs:** https://help.smartreach.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartReach/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Account](actions/create-or-update-account.md) | create | Finds an account in SmartReach, or creates one if needed. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from SmartReach. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from SmartReach. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from SmartReach. |
| [Get Campaign Channel Settings](actions/get-campaign-channel-settings.md) | read | Retrieves campaign channel settings from SmartReach. |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read | Retrieves campaign stats from SmartReach. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from SmartReach. |
| [Update Campaign Status](actions/update-campaign-status.md) | update | Updates campaign status in SmartReach. |

### Do Not Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domains to Do Not Contact List](actions/add-domains-to-do-not-contact-list.md) | create | Adds domains to the do not contact list in SmartReach. |
| [Add Emails to Do Not Contact List](actions/add-emails-to-do-not-contact-list.md) | create | Adds emails to the do not contact list in SmartReach. |
| [List Do Not Contact List](actions/list-do-not-contact-list.md) | read | Retrieves do not contact entries from SmartReach. |
| [Remove Do Not Contact Entries](actions/remove-do-not-contact-entries.md) | delete | Deletes do not contact entries from SmartReach. |

### Email Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Setting](actions/get-email-setting.md) | read | Retrieves an email setting from SmartReach. |
| [List Email Settings](actions/list-email-settings.md) | read | Retrieves email settings from SmartReach. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Update Prospects](actions/add-or-update-prospects.md) | create | Finds prospects in SmartReach, or creates them if needed. |
| [Add Prospects To Campaign](actions/add-prospects-to-campaign.md) | create | Adds prospects to a campaign in SmartReach. |
| [List Campaign Prospects](actions/list-campaign-prospects.md) | read | Retrieves campaign prospects from SmartReach. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospects from SmartReach. |
| [Remove Prospects From Campaign](actions/remove-prospects-from-campaign.md) | update | Removes prospects from a campaign in SmartReach. |
| [Update Prospect Status](actions/update-prospect-status.md) | update | Updates prospect status in SmartReach. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Update Task Status](actions/update-task-status.md) | update | Updates task status in SmartReach. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from SmartReach. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from SmartReach. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from SmartReach. |
| [List Users](actions/list-users.md) | read | Retrieves users from SmartReach. |

