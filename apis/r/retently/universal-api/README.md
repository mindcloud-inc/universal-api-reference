# <img src="https://images.mindcloud.co/apps/icons/retently_1773931160351.png" alt="Retently logo" width="28" height="28"> Retently: Universal API

Manage customers, campaigns, surveys, and NPS feedback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/retently/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.retently.com
- **Vendor API docs:** https://www.retently.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attributes[].name": "Ava Chen",
    "attributes[].op": "string",
    "attributes[].value": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Reports](actions/list-campaign-reports.md) | read | Retrieves a list of campaign reports from Retently. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Retently. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Retently by ID or domain. |
| [List Companies](actions/list-companies.md) | read | Retrieves a list of companies from Retently. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customers](actions/delete-customers.md) | delete | Deletes existing customer records from Retently. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Retently by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Retently. |
| [Unsubscribe Customers](actions/unsubscribe-customers.md) | update | Unsubscribes customers from surveys in Retently. |
| [Upsert Customers](actions/upsert-customers.md) | update | Creates or updates customers in Retently. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of email templates from Retently. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Add Suppressed Email](actions/add-suppressed-email.md) | create | Creates a suppressed email entry in Retently. |
| [List Suppressed Emails](actions/list-suppressed-emails.md) | read | Retrieves a list of suppressed emails from Retently. |
| [Remove Suppressed Email](actions/remove-suppressed-email.md) | delete | Deletes a suppressed email entry from Retently. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Trends](actions/get-group-trends.md) | read | Retrieves trend data for a group from Retently. |
| [List Trend Groups](actions/list-trend-groups.md) | read | Retrieves a list of trend groups from Retently. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Outbox](actions/list-outbox.md) | read | Retrieves a list of sent surveys from Retently. |
| [Send Transactional Survey](actions/send-transactional-survey.md) | create | Sends a transactional survey through Retently. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Score](actions/get-latest-score.md) | read | Retrieves the latest metric score from Retently. |

### Satisfaction Responses

| Action | Operation | Description |
| --- | --- | --- |
| [Add Feedback Tags](actions/add-feedback-tags.md) | update | Updates tags on a feedback response in Retently. |
| [Add Feedback Topics](actions/add-feedback-topics.md) | update | Updates topics on a feedback response in Retently. |
| [Get Feedback](actions/get-feedback.md) | read | Retrieves a feedback response from Retently by ID. |
| [List Feedback](actions/list-feedback.md) | read | Retrieves a list of feedback responses from Retently. |

### Suppressed Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Suppressed Domain](actions/add-suppressed-domain.md) | create | Creates a suppressed domain entry in Retently. |
| [List Suppressed Domains](actions/list-suppressed-domains.md) | read | Retrieves a list of suppressed domains from Retently. |
| [Remove Suppressed Domain](actions/remove-suppressed-domain.md) | delete | Deletes a suppressed domain entry from Retently. |

