# <img src="https://images.mindcloud.co/apps/icons/instasent_1774635772987.png" alt="Instasent logo" width="28" height="28"> Instasent: Universal API

Instasent is an SMS marketing and audience engagement platform for managing projects, audiences, data sources, and direct SMS delivery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instasent/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://instasent.com/
- **Vendor API docs:** https://instasent.stoplight.io/docs/instasent/8j57yi7wown1z-instasent-product-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instasent/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [Aggregate Audience](actions/aggregate-audience.md) | read |  |
| [Get Audience Contact](actions/get-audience-contact.md) | read |  |
| [Get Audience Contact by User ID](actions/get-audience-contact-by-user-id.md) | read |  |
| [Get Project Attribute Specs](actions/get-project-attribute-specs.md) | read |  |
| [Scroll Audience](actions/scroll-audience.md) | read |  |
| [Search Audience](actions/search-audience.md) | read |  |
| [Search Audience by Email](actions/search-audience-by-email.md) | read |  |
| [Search Audience by Phone](actions/search-audience-by-phone.md) | read |  |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create Datasource](actions/create-datasource.md) | create |  |
| [Delete Stream Record](actions/delete-stream-record.md) | delete |  |
| [Get Datasource](actions/get-datasource.md) | read |  |
| [Get Datasource Stats](actions/get-datasource-stats.md) | read |  |
| [Get Datasource Stream](actions/get-datasource-stream.md) | read |  |
| [Get Datasource Stream Specs](actions/get-datasource-stream-specs.md) | read |  |
| [Get Stream Contact](actions/get-stream-contact.md) | read |  |
| [List Datasources](actions/list-datasources.md) | read |  |
| [Push Stream Data](actions/push-stream-data.md) | create |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Parameter Specs](actions/get-event-parameter-specs.md) | read |  |
| [Get Project Event Specs](actions/get-project-event-specs.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS](actions/get-sms.md) | read |  |
| [List SMS Senders](actions/list-sms-senders.md) | read |  |
| [Send Direct SMS](actions/send-direct-sms.md) | create |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Info](actions/get-project-info.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

