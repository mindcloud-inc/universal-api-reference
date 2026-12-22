# <img src="https://images.mindcloud.co/apps/icons/nicereply_1775768651684.png" alt="Nicereply logo" width="28" height="28"> Nicereply: Universal API

Collect feedback, run surveys, and analyze customer experience

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nicereply/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nicereply.com
- **Vendor API docs:** https://cdn.nicereply.com/s/api/latest/reference/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Rating Values Settings](actions/get-rating-values-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nicereply/actions/get-rating-values-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves details for a customer from Nicereply. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Nicereply. |

### Feedback Object

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback Object](actions/create-feedback-object.md) | create | Creates a feedback object in Nicereply. |
| [Get Feedback Object](actions/get-feedback-object.md) | read | Retrieves a feedback object from Nicereply. |
| [List Feedback Objects](actions/list-feedback-objects.md) | read | Retrieves a list of feedback objects from Nicereply. |

### Feedback Object Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feedback Object Group](actions/get-feedback-object-group.md) | read | Retrieves a feedback object group from Nicereply. |
| [List Feedback Object Groups](actions/list-feedback-object-groups.md) | read | Retrieves feedback object groups from Nicereply. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Retrieves a list of integrations from Nicereply. |

### Rating Values

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rating Values Settings](actions/get-rating-values-settings.md) | read | Retrieves rating value settings from Nicereply. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response](actions/create-response.md) | create | Creates a new response in Nicereply. |
| [Get Response](actions/get-response.md) | read | Retrieves details for a response from Nicereply. |
| [List Feedback Object Group Responses](actions/list-feedback-object-group-responses.md) | read | Retrieves responses for a feedback object group in Nicereply. |
| [List Feedback Object Responses](actions/list-feedback-object-responses.md) | read | Retrieves responses for a feedback object in Nicereply. |
| [List Responses](actions/list-responses.md) | read | Retrieves a list of responses from Nicereply. |
| [List Survey Responses](actions/list-survey-responses.md) | read | Retrieves responses for a survey in Nicereply. |
| [Update Response Feedback Object](actions/update-response-feedback-object.md) | update | Updates a response's feedback object in Nicereply. |

### Response Issue Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Issue Status](actions/get-response-issue-status.md) | read | Retrieves a response issue status from Nicereply. |
| [Ignore Response Issue Status](actions/ignore-response-issue-status.md) | update | Ignores a response issue in Nicereply. |
| [Resolve Response Issue Status](actions/resolve-response-issue-status.md) | update | Resolves a response issue in Nicereply. |

### Response Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Response Tags](actions/assign-response-tags.md) | update | Assigns a tag to a response in Nicereply. |
| [Unassign Response Tags](actions/unassign-response-tags.md) | delete | Unassigns a tag from a response in Nicereply. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read | Retrieves details for a survey from Nicereply. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves a list of surveys from Nicereply. |

### Survey Distribution

| Action | Operation | Description |
| --- | --- | --- |
| [View Survey Distribution](actions/view-survey-distribution.md) | read | Retrieves survey distribution settings from Nicereply. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Nicereply. |
| [Get Tag](actions/get-tag.md) | read | Retrieves details for a tag from Nicereply. |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from Nicereply. |

### Ticket Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Ticket Link](actions/get-response-ticket-link.md) | read | Retrieves a response ticket link from Nicereply. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves details for a user from Nicereply. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Nicereply. |

