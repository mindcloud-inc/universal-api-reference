# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-31-at-15_1774980163214.png" alt="Pitchbox logo" width="28" height="28"> Pitchbox: Universal API

Pitchbox is a link building, influencer outreach, and content promotion platform with API access to campaigns, projects, opportunities, contacts, emails, and reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pitchbox/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pitchbox.com
- **Vendor API docs:** https://apiv2.pitchbox.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign By Id](actions/get-campaign-by-id.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |

### Campaign Outreach Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Outreach Settings](actions/get-campaign-outreach-settings.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact By Id](actions/get-contact-by-id.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |

### Discovery Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery Types](actions/list-discovery-types.md) | read |  |

### Email Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Accounts](actions/list-email-accounts.md) | read |  |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Submissions](actions/list-form-submissions.md) | read |  |

### Inbound Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbound Emails](actions/list-inbound-emails.md) | read |  |

### Metrics Filter Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Metrics Filter Template](actions/create-metrics-filter-template.md) | create |  |
| [Delete Metrics Filter Template](actions/delete-metrics-filter-template.md) | delete |  |
| [List Metrics Filter Templates](actions/list-metrics-filter-templates.md) | read |  |
| [Update Metrics Filter Template](actions/update-metrics-filter-template.md) | update |  |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Milestones](actions/list-opportunity-milestones.md) | read |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity By Id](actions/get-opportunity-by-id.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |

### Opportunity Custom Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Custom Field Values](actions/list-opportunity-custom-field-values.md) | read |  |

### Opportunity Milestone History

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Milestone History](actions/list-opportunity-milestone-history.md) | read |  |

### Opportunity Personalization Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Personalization Field Values](actions/list-opportunity-personalization-field-values.md) | read |  |

### Outreach Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Outreach Emails](actions/list-outreach-emails.md) | read |  |

### Personalization Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Personalization Fields](actions/list-personalization-fields.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reports Info](actions/get-reports-info.md) | read |  |

### Sent Reply Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Sent Reply Emails](actions/list-sent-reply-emails.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign Tag](actions/add-campaign-tag.md) | create |  |
| [Delete Campaign Tag](actions/delete-campaign-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

