# <img src="https://images.mindcloud.co/apps/icons/unnamed-9_1774636179187.png" alt="SurveySparrow logo" width="28" height="28"> SurveySparrow: Universal API

Create, send, and analyze surveys, manage contacts, and automate feedback workflows in SurveySparrow.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/surveySparrow/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://surveysparrow.com/
- **Vendor API docs:** https://developers.surveysparrow.com/rest-apis/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Translation](actions/export-translation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "languageCode": "string"
  }
}'
```

## Actions (46)

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Log](actions/get-audit-log.md) | read | Retrieves an audit log from SurveySparrow. |
| [List Audit Logs](actions/list-audit-logs.md) | read | Retrieves audit logs from SurveySparrow. |

### Audit Log Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audit Log Event](actions/create-audit-log-event.md) | create | Creates a subscribed audit log event in SurveySparrow. |
| [Delete Audit Log Event](actions/delete-audit-log-event.md) | delete | Deletes a subscribed audit log event from SurveySparrow. |
| [List Audit Log Events](actions/list-audit-log-events.md) | read | Retrieves subscribed audit log events from SurveySparrow. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from SurveySparrow. |
| [List Channels](actions/list-channels.md) | read | Retrieves all channels from SurveySparrow. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in SurveySparrow. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from SurveySparrow. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from SurveySparrow. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contacts from SurveySparrow. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in SurveySparrow. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in SurveySparrow. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from SurveySparrow. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from SurveySparrow. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves all contact lists from SurveySparrow. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in SurveySparrow. |

### Contact Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Property](actions/create-contact-property.md) | create | Creates a new contact property in SurveySparrow. |
| [Delete Contact Property](actions/delete-contact-property.md) | delete | Deletes an existing contact property from SurveySparrow. |
| [List Contact Properties](actions/list-contact-properties.md) | read | Retrieves all contact properties from SurveySparrow. |
| [Update Contact Property](actions/update-contact-property.md) | update | Updates an existing contact property in SurveySparrow. |

### Expression

| Action | Operation | Description |
| --- | --- | --- |
| [List Expressions](actions/list-expressions.md) | read | Retrieves survey expressions from SurveySparrow. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Create Language](actions/create-language.md) | create | Creates a custom language in SurveySparrow. |
| [List Languages](actions/list-languages.md) | read | Retrieves translation languages from SurveySparrow. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Questions](actions/list-questions.md) | read | Retrieves survey questions from SurveySparrow. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses](actions/list-responses.md) | read | Retrieves all responses from SurveySparrow. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves all roles from SurveySparrow. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read | Retrieves a survey from SurveySparrow. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves all surveys from SurveySparrow. |

### Survey Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Folder](actions/create-survey-folder.md) | create | Creates a new survey folder in SurveySparrow. |
| [Delete Survey Folder](actions/delete-survey-folder.md) | delete | Deletes an existing survey folder from SurveySparrow. |
| [Get Survey Folder](actions/get-survey-folder.md) | read | Retrieves a survey folder from SurveySparrow. |
| [List Survey Folders](actions/list-survey-folders.md) | read | Retrieves all survey folders from SurveySparrow. |
| [Update Survey Folder](actions/update-survey-folder.md) | update | Updates an existing survey folder in SurveySparrow. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves all teams from SurveySparrow. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Export Translation](actions/export-translation.md) | read | Retrieves a translation Excel file from SurveySparrow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from SurveySparrow. |
| [List Users](actions/list-users.md) | read | Retrieves all users from SurveySparrow. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Variables](actions/create-survey-variables.md) | create | Creates survey variables in SurveySparrow. |
| [Create Variable](actions/create-variable.md) | create | Creates a survey variable in SurveySparrow. |
| [Delete Variable](actions/delete-variable.md) | delete | Deletes a survey variable from SurveySparrow. |
| [List Variables](actions/list-variables.md) | read | Retrieves survey variables from SurveySparrow. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in SurveySparrow. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from SurveySparrow. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhooks from SurveySparrow. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in SurveySparrow. |

