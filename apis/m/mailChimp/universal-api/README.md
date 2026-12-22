# <img src="https://images.mindcloud.co/apps/icons/mailchimp_1772734172730.png" alt="Mailchimp logo" width="28" height="28"> Mailchimp: Universal API

Manage audiences, create campaigns, automate emails, and track engagement.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailChimp/latest
- **Category:** Marketing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailchimp.com/
- **Vendor API docs:** https://mailchimp.com/developer/marketing/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Audiences](actions/list-audiences.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/list-audiences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Add Audience](actions/add-audience.md) | create | Creates a new audience in Mailchimp. |
| [Get Audience](actions/get-audience.md) | read | Retrieves an audience from Mailchimp. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from Mailchimp. |
| [Update Audience](actions/update-audience.md) | update | Updates an existing audience in Mailchimp. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Mailchimp. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Mailchimp. |
| [Get Campaign Content](actions/get-campaign-content.md) | read | Retrieves campaign content from Mailchimp. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Mailchimp. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules a campaign in Mailchimp. |
| [Send Campaign](actions/send-campaign.md) | update | Sends a campaign from Mailchimp. |
| [Set Campaign Content](actions/set-campaign-content.md) | update | Updates campaign content in Mailchimp. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Mailchimp. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer](actions/add-customer.md) | create | Creates a new customer in a Mailchimp e-commerce store. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from a Mailchimp e-commerce store. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from a Mailchimp e-commerce store. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from a Mailchimp e-commerce store. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in a Mailchimp e-commerce store. |
| [Upsert Customer](actions/upsert-customer.md) | update | Creates or updates a customer in a Mailchimp e-commerce store. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Audience Member](actions/add-audience-member.md) | create | Creates a new member in a Mailchimp audience. |
| [Archive Audience Member](actions/archive-audience-member.md) | delete | Archives a member in a Mailchimp audience. |
| [Get Audience Member](actions/get-audience-member.md) | read | Retrieves a member from a Mailchimp audience. |
| [List Audience Members](actions/list-audience-members.md) | read | Retrieves members from a Mailchimp audience. |
| [Update Audience Member](actions/update-audience-member.md) | update | Updates an existing member in a Mailchimp audience. |
| [Upsert Audience Member](actions/upsert-audience-member.md) | update | Finds a member in Mailchimp, or creates one if no match is found. |

### Mergefield

| Action | Operation | Description |
| --- | --- | --- |
| [Add Merge Field](actions/add-merge-field.md) | create | Creates a new merge field in a Mailchimp audience. |
| [List Merge Fields](actions/list-merge-fields.md) | read | Retrieves merge fields from a Mailchimp audience. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Report](actions/get-campaign-report.md) | read | Retrieves a campaign report from Mailchimp. |
| [List Reports](actions/list-reports.md) | read | Retrieves campaign reports from Mailchimp. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Audience Segment](actions/add-audience-segment.md) | create | Creates a new segment in a Mailchimp audience. |
| [Get Audience Segment](actions/get-audience-segment.md) | read | Retrieves a segment from a Mailchimp audience. |
| [List Audience Segments](actions/list-audience-segments.md) | read | Retrieves segments from a Mailchimp audience. |
| [Update Audience Segment](actions/update-audience-segment.md) | update | Updates an existing segment in a Mailchimp audience. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Add E-commerce Store](actions/add-e-commerce-store.md) | create | Creates a new e-commerce store in Mailchimp. |
| [Delete E-commerce Store](actions/delete-e-commerce-store.md) | delete | Deletes an existing e-commerce store from Mailchimp. |
| [Get E-commerce Store](actions/get-e-commerce-store.md) | read | Retrieves an e-commerce store from Mailchimp. |
| [List E-commerce Stores](actions/list-e-commerce-stores.md) | read | Retrieves e-commerce stores from Mailchimp. |
| [Update E-commerce Store](actions/update-e-commerce-store.md) | update | Updates an existing e-commerce store in Mailchimp. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Tags](actions/list-member-tags.md) | read | Retrieves tags for a member from a Mailchimp audience. |
| [Update Member Tags](actions/update-member-tags.md) | update | Updates tags for a member in a Mailchimp audience. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Mailchimp. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Mailchimp. |

