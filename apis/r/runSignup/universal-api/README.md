# <img src="https://images.mindcloud.co/apps/icons/run-signup_1773939854144.png" alt="RunSignup logo" width="28" height="28"> RunSignup: Universal API

RunSignup is a race-registration and event-operations platform with APIs for race data, participants, results, fundraising, and related race-management workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/runSignup/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://runsignup.com
- **Vendor API docs:** https://runsignup.com/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Races](actions/list-races.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/list-races/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bib Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Bib and Chip Numbers](actions/assign-bib-and-chip-numbers.md) | update |  |
| [List Bib and Chip Numbers](actions/list-bib-and-chip-numbers.md) | read |  |

### Bib Validation Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bib Validation Settings](actions/get-bib-validation-settings.md) | read |  |

### Corporate Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Corporate Teams](actions/list-corporate-teams.md) | read |  |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Edit Coupon](actions/add-or-edit-coupon.md) | update |  |
| [List Coupons](actions/list-coupons.md) | read |  |

### Event Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Results](actions/list-event-results.md) | read |  |

### Event Result Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Result Set](actions/create-event-result-set.md) | create |  |
| [Edit Event Result Set](actions/edit-event-result-set.md) | update |  |
| [List Event Result Sets](actions/list-event-result-sets.md) | read |  |

### Event Start Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Start Time](actions/get-event-start-time.md) | read |  |

### Event Transfer Registration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Active Registration ID for Event Transfers](actions/get-current-active-registration-id-for-event-transfers.md) | read |  |

### Race

| Action | Operation | Description |
| --- | --- | --- |
| [Get Race](actions/get-race.md) | read |  |
| [List Races](actions/list-races.md) | read |  |

### Race Corral

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Edit Race Corrals](actions/create-or-edit-race-corrals.md) | update |  |
| [Delete Race Corrals](actions/delete-race-corrals.md) | delete |  |
| [List Race Corrals](actions/list-race-corrals.md) | read |  |

### Race Description

| Action | Operation | Description |
| --- | --- | --- |
| [Set Race Description](actions/set-race-description.md) | update |  |

### Race Division

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Edit Race Divisions](actions/create-or-edit-race-divisions.md) | update |  |
| [Delete Race Divisions](actions/delete-race-divisions.md) | delete |  |
| [List Race Divisions](actions/list-race-divisions.md) | read |  |

### Race Division Grouping

| Action | Operation | Description |
| --- | --- | --- |
| [List Race Division Groupings](actions/list-race-division-groupings.md) | read |  |

### Race Donation

| Action | Operation | Description |
| --- | --- | --- |
| [List Race Donations](actions/list-race-donations.md) | read |  |

### Race Fundraiser

| Action | Operation | Description |
| --- | --- | --- |
| [List Race Fundraisers](actions/list-race-fundraisers.md) | read |  |

### Race Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Edit Race Participants](actions/add-or-edit-race-participants.md) | update |  |
| [Delete Participants](actions/delete-participants.md) | delete |  |
| [List Race Participants](actions/list-race-participants.md) | read |  |

### Race Participant Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Race Participant Counts](actions/get-race-participant-counts.md) | read |  |

### Race Participant Event

| Action | Operation | Description |
| --- | --- | --- |
| [Switch Participant Events](actions/switch-participant-events.md) | update |  |

### Race Sync Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Update Race Syncing Settings](actions/update-race-syncing-settings.md) | update |  |

### Race Team

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Edit Race Groups and Teams](actions/add-or-edit-race-groups-and-teams.md) | update |  |
| [Create or Edit Race Teams](actions/create-or-edit-race-teams.md) | update |  |
| [List Race Groups and Teams](actions/list-race-groups-and-teams.md) | read |  |

### Race Team Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Race Group and Team Types](actions/list-race-group-and-team-types.md) | read |  |
| [Manage Race Group and Team Types](actions/manage-race-group-and-team-types.md) | update |  |

### Race Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Race Theme](actions/get-race-theme.md) | read |  |

### Race Url

| Action | Operation | Description |
| --- | --- | --- |
| [Set Race URLs](actions/set-race-urls.md) | update |  |

### Removed Race Participant

| Action | Operation | Description |
| --- | --- | --- |
| [List Removed Race Participants](actions/list-removed-race-participants.md) | read |  |

### Timing Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Timing Data](actions/list-timing-data.md) | read |  |

### Waiver Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Sign Waivers](actions/sign-waivers.md) | create |  |

