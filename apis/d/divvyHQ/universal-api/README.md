# <img src="https://images.mindcloud.co/apps/icons/divvy-hq_1775150304310.png" alt="DivvyHQ logo" width="28" height="28"> DivvyHQ: Universal API

DivvyHQ is a content planning and production workflow platform for marketing and content teams. This app connects to DivvyHQ's Enterprise Accounts API for calendars, content items, campaigns, production tasks, team members, and related workflow data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/divvyHQ/latest
- **Category:** Marketing
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lytho.com/
- **Vendor API docs:** https://developer.divvyhq.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Allowed Content Type In Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Allowed Content Types In Calendars](actions/list-allowed-content-types-in-calendars.md) | read |  |
| [Patch Allowed Content Type In Calendar](actions/patch-allowed-content-type-in-calendar.md) | update |  |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Entry](actions/get-calendar-entry.md) | read |  |
| [List Calendar Entries](actions/list-calendar-entries.md) | read |  |
| [Search Calendar Entries](actions/search-calendar-entries.md) | read |  |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [Create Simple Calendar](actions/create-simple-calendar.md) | create |  |
| [Get Base Calendar](actions/get-base-calendar.md) | read |  |
| [Get Simple Calendar](actions/get-simple-calendar.md) | read |  |
| [List Base Calendars](actions/list-base-calendars.md) | read |  |
| [Patch Simple Calendar](actions/patch-simple-calendar.md) | update |  |
| [Update Simple Calendar](actions/update-simple-calendar.md) | update |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Patch Campaign](actions/patch-campaign.md) | update |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Content Item](actions/create-content-item.md) | create |  |
| [Get Content Item](actions/get-content-item.md) | read |  |
| [List Content Items](actions/list-content-items.md) | read |  |
| [Patch Content Item](actions/patch-content-item.md) | update |  |
| [Update Content Item](actions/update-content-item.md) | update |  |

### Parent Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parent Calendar](actions/get-parent-calendar.md) | read |  |
| [List Parent Calendars](actions/list-parent-calendars.md) | read |  |

### Role In Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role In Calendar](actions/get-role-in-calendar.md) | read |  |
| [List Roles In Calendars](actions/list-roles-in-calendars.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Production Task](actions/create-production-task.md) | create |  |
| [Get Production Task](actions/get-production-task.md) | read |  |
| [List Production Tasks](actions/list-production-tasks.md) | read |  |
| [Patch Production Task](actions/patch-production-task.md) | update |  |
| [Update Production Task](actions/update-production-task.md) | update |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Member](actions/get-team-member.md) | read |  |
| [List Team Members](actions/list-team-members.md) | read |  |

