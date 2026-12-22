# <img src="https://images.mindcloud.co/apps/icons/harvestr_1774534460343.png" alt="Harvestr.io logo" width="28" height="28"> Harvestr.io: Universal API

Harvestr is product management software for high-growth B2B SaaS teams, with APIs for users, companies, discoveries, feedback, messages, attributes, and related resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/harvestr/latest
- **Category:** Productivity / Project Management
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://harvestr.io
- **Vendor API docs:** https://developers.harvestr.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (32)

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Attributes](actions/list-company-attributes.md) | read |  |
| [List User Attributes](actions/list-user-attributes.md) | read |  |

### Attribute Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Attribute Values](actions/list-company-attribute-values.md) | read |  |
| [List User Attribute Values](actions/list-user-attribute-values.md) | read |  |
| [Update Company Attribute Values](actions/update-company-attribute-values.md) | update |  |
| [Update User Attribute Values](actions/update-user-attribute-values.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Retrieve Company](actions/retrieve-company.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [List Components](actions/list-components.md) | read |  |
| [Retrieve Component](actions/retrieve-component.md) | read |  |

### Custom Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Inboxes](actions/list-custom-inboxes.md) | read |  |

### Discovery

| Action | Operation | Description |
| --- | --- | --- |
| [List Discoveries](actions/list-discoveries.md) | read |  |
| [Retrieve Discovery](actions/retrieve-discovery.md) | read |  |
| [Update Discovery](actions/update-discovery.md) | update |  |

### Discovery State

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discovery State](actions/get-discovery-state.md) | read |  |
| [List Discovery States](actions/list-discovery-states.md) | read |  |
| [Retrieve Discovery State](actions/retrieve-discovery-state.md) | read |  |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create |  |
| [List Discovery Feedback](actions/list-discovery-feedback.md) | read |  |
| [List Feedback](actions/list-feedback.md) | read |  |
| [List Message Feedback](actions/list-message-feedback.md) | read |  |
| [Retrieve Feedback](actions/retrieve-feedback.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create |  |
| [List Messages](actions/list-messages.md) | read |  |
| [Retrieve Message](actions/retrieve-message.md) | read |  |
| [Update Message](actions/update-message.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [List Users](actions/list-users.md) | read |  |
| [Retrieve User](actions/retrieve-user.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

