# <img src="https://images.mindcloud.co/apps/icons/images-1_1773522974147.png" alt="CleverReach logo" width="28" height="28"> CleverReach: Universal API

Create newsletters, automate campaigns, and manage recipients in CleverReach

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cleverReach/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cleverreach.com/
- **Vendor API docs:** https://rest.cleverreach.com/explorer/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cleverReach/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attribute Limits](actions/get-attribute-limits.md) | read | Retrieves account attribute limits from CleverReach. |
| [List Attributes](actions/list-attributes.md) | read | Retrieves local and global attributes from CleverReach. |

### Blacklist Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blacklist Entry](actions/get-blacklist-entry.md) | read | Retrieves a blacklist entry from CleverReach by email address. |
| [List Blacklist Entries](actions/list-blacklist-entries.md) | read | Retrieves blacklisted email entries from CleverReach. |

### Bounce

| Action | Operation | Description |
| --- | --- | --- |
| [List Bounces](actions/list-bounces.md) | read | Retrieves account bounce records from CleverReach. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a deprecated form from CleverReach. |
| [Get Form Embedded Code](actions/get-form-embedded-code.md) | read | Retrieves deprecated embedded form code from CleverReach. |
| [List Forms](actions/list-forms.md) | read | Retrieves deprecated signup forms from CleverReach. |
| [List Group Forms](actions/list-group-forms.md) | read | Retrieves deprecated group forms from CleverReach. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from CleverReach by group ID. |
| [Get Group Stats](actions/get-group-stats.md) | read | Retrieves statistics for a group in CleverReach. |
| [List Groups](actions/list-groups.md) | read | Retrieves receiver groups from your CleverReach account. |

### Group Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Attributes](actions/list-group-attributes.md) | read | Retrieves local group attributes from CleverReach. |

### Group Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Filter](actions/get-group-filter.md) | read | Retrieves a group filter from CleverReach. |
| [Get Group Filter Stats](actions/get-group-filter-stats.md) | read | Retrieves statistics for a group filter in CleverReach. |
| [List Group Filters](actions/list-group-filters.md) | read | Retrieves saved group filters from CleverReach. |

### Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mailing](actions/get-mailing.md) | read | Retrieves a mailing from CleverReach by mailing ID. |
| [List Mailing Links](actions/list-mailing-links.md) | read | Retrieves links for a mailing in CleverReach. |
| [List Mailings](actions/list-mailings.md) | read | Retrieves mailings from your CleverReach account. |

### Receiver

| Action | Operation | Description |
| --- | --- | --- |
| [Count Group Filter Receivers](actions/count-group-filter-receivers.md) | read | Retrieves a receiver count for a group filter in CleverReach. |
| [Get Group Receiver](actions/get-group-receiver.md) | read | Retrieves a group receiver from CleverReach. |
| [Get Receiver](actions/get-receiver.md) | read | Retrieves a receiver from CleverReach by receiver ID. |
| [List Group Filter Receivers](actions/list-group-filter-receivers.md) | read | Retrieves group filter receivers from CleverReach. |
| [List Group Receivers](actions/list-group-receivers.md) | read | Retrieves receivers for a group in CleverReach. |
| [List Receiver Groups](actions/list-receiver-groups.md) | read | Retrieves groups for a receiver in CleverReach. |

### Receiver Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Receiver Events](actions/list-group-receiver-events.md) | read | Retrieves receiver events for a group receiver in CleverReach. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report from CleverReach by report ID. |
| [Get Report Stats](actions/get-report-stats.md) | read | Retrieves report statistics from CleverReach by reporting mode. |
| [List Report Receivers by State](actions/list-report-receivers-by-state.md) | read | Retrieves report receivers from CleverReach by delivery state. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from your CleverReach account. |

