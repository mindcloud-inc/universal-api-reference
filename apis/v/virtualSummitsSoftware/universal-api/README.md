# <img src="https://images.mindcloud.co/apps/icons/download-1_1775505216253.png" alt="Virtual Summits Software logo" width="28" height="28"> Virtual Summits Software: Universal API

Access summit, presentation, sponsor, landing page, session, and attendee data from Virtual Summits Software.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/virtualSummitsSoftware/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://virtualsummits.com/
- **Vendor API docs:** https://support.virtualsummits.com/hc/en-us/sections/360013135012-Integrations

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Summit Attendees](actions/list-summit-attendees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtualSummitsSoftware/actions/list-summit-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "summitId": "4463"
  }
}'
```

## Actions (12)

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [List Summit Attendees](actions/list-summit-attendees.md) | read |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Summit Categories](actions/list-summit-categories.md) | read |  |

### Landing Pages

| Action | Operation | Description |
| --- | --- | --- |
| [List Summit Landing Pages](actions/list-summit-landing-pages.md) | read |  |

### Presentations

| Action | Operation | Description |
| --- | --- | --- |
| [List Summit Presentations](actions/list-summit-presentations.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [List Summit Sessions](actions/list-summit-sessions.md) | read |  |

### Speaker Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Speaker Application Questions](actions/list-speaker-application-questions.md) | read |  |

### Sponsors

| Action | Operation | Description |
| --- | --- | --- |
| [List Sponsorship Tiers](actions/list-sponsorship-tiers.md) | read |  |
| [List Summit Sponsors](actions/list-summit-sponsors.md) | read |  |

### Summits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Summit](actions/get-summit.md) | read |  |
| [List Summits](actions/list-summits.md) | read |  |

### Tiers

| Action | Operation | Description |
| --- | --- | --- |
| [List Tier Items](actions/list-tier-items.md) | read |  |
| [List Tier Levels](actions/list-tier-levels.md) | read |  |

