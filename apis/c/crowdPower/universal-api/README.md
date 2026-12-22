# <img src="https://images.mindcloud.co/apps/icons/crowd-power_1774879312512.png" alt="CrowdPower logo" width="28" height="28"> CrowdPower: Universal API

Customer engagement platform for SaaS teams, with customer data, campaigns, segments, events, tags, and project automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crowdPower/latest
- **Category:** Support / Customer Success
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crowdpower.io
- **Vendor API docs:** https://documenter.getpostman.com/view/17896162/UV5TFKbh

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project](actions/get-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation](actions/get-automation.md) | read | Retrieves an automation from CrowdPower. |
| [Get Automations](actions/get-automations.md) | read | Retrieves automations from CrowdPower. |
| [Get Broadcast](actions/get-broadcast.md) | read | Retrieves a broadcast from CrowdPower. |
| [Get Broadcasts](actions/get-broadcasts.md) | read | Retrieves broadcasts from CrowdPower. |

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Charges](actions/get-customer-charges.md) | read | Retrieves charges for a customer in CrowdPower. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from CrowdPower. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trait](actions/get-trait.md) | read | Retrieves a trait from CrowdPower. |
| [Get Traits](actions/get-traits.md) | read | Retrieves traits from CrowdPower. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Notes](actions/add-notes.md) | update | Updates customer notes in CrowdPower. |
| [Create Customer with Email](actions/create-customer-with-email.md) | create | Creates a customer in CrowdPower with an email address. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from CrowdPower. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from CrowdPower. |
| [Get Customers](actions/get-customers.md) | read | Retrieves customers from CrowdPower. |
| [Unsubscribe from All Emails](actions/unsubscribe-from-all-emails.md) | update | Unsubscribes a customer from all emails in CrowdPower. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Events](actions/get-customer-events.md) | read | Retrieves events for a customer in CrowdPower. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from CrowdPower. |
| [Get Events](actions/get-events.md) | read | Retrieves events from CrowdPower. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Members](actions/get-members.md) | read | Retrieves campaign members from CrowdPower. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Pages](actions/get-customer-pages.md) | read | Retrieves pages for a customer in CrowdPower. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from CrowdPower. |
| [Get Projects](actions/get-projects.md) | read | Retrieves projects for a company in CrowdPower. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in CrowdPower. |
| [Update Project Theme](actions/update-project-theme.md) | update | Updates a project theme in CrowdPower. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from CrowdPower. |
| [Get Segments](actions/get-segments.md) | read | Retrieves segments from CrowdPower. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag](actions/add-tag.md) | create | Adds a tag to a customer in CrowdPower. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from CrowdPower. |
| [Get Tags](actions/get-tags.md) | read | Retrieves tags from CrowdPower. |
| [Remove Tag](actions/remove-tag.md) | delete | Removes a tag from a customer in CrowdPower. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Templates](actions/get-templates.md) | read | Retrieves templates from CrowdPower. |

