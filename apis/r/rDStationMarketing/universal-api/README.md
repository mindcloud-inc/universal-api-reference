# <img src="https://images.mindcloud.co/apps/icons/62449537809bb9263d1cdacc-logo2_1773255316218.png" alt="RD Station Marketing logo" width="28" height="28"> RD Station Marketing: Universal API

RD Station Marketing: Manage contacts, conversions, events, and marketing workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rDStationMarketing/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rdstation.com/
- **Vendor API docs:** https://developers.rdstation.com/reference/introducao-rdsm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Custom Fields](actions/list-custom-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversion Asset Statistics](actions/get-conversion-asset-statistics.md) | read |  |
| [Get Email Marketing Statistics](actions/get-email-marketing-statistics.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag to Contact by UUID or Email](actions/add-tag-to-contact-by-uuid-or-email.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact by UUID or Email](actions/delete-contact-by-uuid-or-email.md) | delete |  |
| [Get Contact by UUID or Email](actions/get-contact-by-uuid-or-email.md) | read |  |
| [Get Contact Default Funnel by UUID or Email](actions/get-contact-default-funnel-by-uuid-or-email.md) | read |  |
| [List Contact Events](actions/list-contact-events.md) | read |  |
| [Update Contact by UUID or Email](actions/update-contact-by-uuid-or-email.md) | update |  |
| [Update Contact Default Funnel by UUID or Email](actions/update-contact-default-funnel-by-uuid-or-email.md) | update |  |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Delete Custom Field](actions/delete-custom-field.md) | delete |  |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |
| [Update Custom Field](actions/update-custom-field.md) | update |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email by ID](actions/get-email-by-id.md) | read |  |
| [List Emails](actions/list-emails.md) | read |  |

### Embeddable

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read |  |

### Landing Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Landing Pages](actions/list-landing-pages.md) | read |  |

### Popup

| Action | Operation | Description |
| --- | --- | --- |
| [List Popups](actions/list-popups.md) | read |  |

### Segmentation

| Action | Operation | Description |
| --- | --- | --- |
| [List Segmentation Contacts](actions/list-segmentation-contacts.md) | read |  |
| [List Segmentations](actions/list-segmentations.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Add Leads to Workflow](actions/add-leads-to-workflow.md) | create |  |
| [Get Workflow by ID](actions/get-workflow-by-id.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |

