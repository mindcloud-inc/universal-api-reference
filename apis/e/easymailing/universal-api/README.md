# <img src="https://images.mindcloud.co/apps/icons/easymailing_1775079785834.png" alt="Easymailing logo" width="28" height="28"> Easymailing: Universal API

Easymailing is an email marketing platform for managing audiences, subscribers, campaigns, templates, automations, and account configuration through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easymailing/latest
- **Category:** Communication / Email Communications
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://easymailing.com/
- **Vendor API docs:** https://developers.easymailing.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Subscription](actions/get-my-subscription.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-my-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Activities](actions/list-member-activities.md) | read | Retrieves member activities from Easymailing. |

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audience](actions/get-audience.md) | read | Retrieves an audience from Easymailing. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from Easymailing. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Easymailing. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Easymailing. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audience Member](actions/get-audience-member.md) | read | Retrieves an audience member from Easymailing. |
| [List Audience Members](actions/list-audience-members.md) | read | Retrieves audience members from Easymailing. |
| [Search Members](actions/search-members.md) | read | Finds members in Easymailing by search query. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Condition Field](actions/get-condition-field.md) | read | Retrieves a condition field from Easymailing. |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from Easymailing. |
| [List Condition Fields](actions/list-condition-fields.md) | read | Retrieves condition fields from Easymailing. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Easymailing. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Form](actions/get-subscription-form.md) | read | Retrieves a subscription form from Easymailing. |
| [Get Subscription Form Publishing Info](actions/get-subscription-form-publishing-info.md) | read | Retrieves subscription form publishing info from Easymailing. |
| [List Subscription Forms](actions/list-subscription-forms.md) | read | Retrieves subscription forms from Easymailing. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Easymailing. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Easymailing. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Easymailing. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Easymailing. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [List Support Tickets](actions/list-support-tickets.md) | read | Retrieves support tickets from Easymailing. |

### Journeys

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation](actions/get-automation.md) | read | Retrieves an automation from Easymailing. |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from Easymailing. |

### Queues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Queue](actions/get-automation-queue.md) | read | Retrieves an automation queue from Easymailing. |
| [List Automation Queues](actions/list-automation-queues.md) | read | Retrieves automation queues from Easymailing. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Easymailing. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Easymailing. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Subscription](actions/get-my-subscription.md) | read | Retrieves your subscription from Easymailing. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Easymailing. |
| [Get Template Schema](actions/get-template-schema.md) | read | Retrieves the template schema from Easymailing. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Easymailing. |

