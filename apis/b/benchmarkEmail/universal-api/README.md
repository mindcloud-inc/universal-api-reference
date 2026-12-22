# <img src="https://images.mindcloud.co/apps/icons/benchmark-email_1773858633704.png" alt="Benchmark Email logo" width="28" height="28"> Benchmark Email: Universal API

Create campaigns, manage contacts, and track email performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/benchmarkEmail/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.benchmarkemail.com
- **Vendor API docs:** https://developer.benchmarkemail.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile Details](actions/get-profile-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/benchmarkEmail/actions/get-profile-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation](actions/get-automation.md) | read | Retrieves an automation from Benchmark Email. |
| [Get Automation Report](actions/get-automation-report.md) | read | Retrieves an automation report from Benchmark Email. |
| [List Automations](actions/list-automations.md) | read | Retrieves a list of automations from Benchmark Email. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Details](actions/get-client-details.md) | read | Retrieves client details from Benchmark Email. |
| [Get Plan](actions/get-plan.md) | read | Retrieves plan details from Benchmark Email. |
| [Get Profile Details](actions/get-profile-details.md) | read | Retrieves client profile details from Benchmark Email. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in a Benchmark Email contact list. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from a Benchmark Email contact list. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Benchmark Email contact list. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Benchmark Email by search criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in a Benchmark Email contact list. |

### Contactlist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a contact list in Benchmark Email. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Benchmark Email. |
| [List Contact Lists](actions/list-contact-lists.md) | read |  |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in Benchmark Email. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-email.md) | create | Creates an email in Benchmark Email. |
| [Get Email](actions/get-email.md) | read | Retrieves an email from Benchmark Email. |
| [Get Email Preview](actions/get-email-preview.md) | read | Retrieves an email preview from Benchmark Email. |
| [List Email Reports](actions/list-email-reports.md) | read | Retrieves a list of email reports from Benchmark Email. |
| [Schedule Email](actions/schedule-email.md) | update | Schedules an email in Benchmark Email. |
| [Update Email](actions/update-email.md) | update | Updates an existing email in Benchmark Email. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Segment](actions/create-contact-segment.md) | create | Creates a contact segment in Benchmark Email. |
| [Get Contact Segment](actions/get-contact-segment.md) | read | Retrieves a contact segment from Benchmark Email. |
| [List Contact Segments](actions/list-contact-segments.md) | read | Retrieves contact segments from Benchmark Email. |

