# <img src="https://images.mindcloud.co/apps/icons/snapaddy-icon_1775839979204.png" alt="snapADDY logo" width="28" height="28"> snapADDY: Universal API

snapADDY APIs for organization users, contact lists and contact items, and VisitReport questionnaires, participants, answers, and attachments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snapADDY/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.snapaddy.com
- **Vendor API docs:** https://developers.snapaddy.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Answer](actions/get-answer.md) | read |  |

### Answer Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Answer Option](actions/get-answer-option.md) | read |  |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Item Attachment](actions/get-contact-item-attachment.md) | read |  |
| [Get Participant Attachment](actions/get-participant-attachment.md) | read |  |

### Contact Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Item](actions/create-contact-item.md) | create |  |
| [Delete Contact Item](actions/delete-contact-item.md) | delete |  |
| [Get Contact Item](actions/get-contact-item.md) | read |  |
| [List Contact Items](actions/list-contact-items.md) | read |  |
| [Update Contact Item](actions/update-contact-item.md) | update |  |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Lists](actions/list-contact-lists.md) | read |  |

### Contact List Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact List Count](actions/get-contact-list-count.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Participant](actions/get-participant.md) | read |  |
| [List Questionnaire Participants](actions/list-questionnaire-participants.md) | read |  |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question](actions/get-question.md) | read |  |

### Question Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question Option](actions/get-question-option.md) | read |  |

### Questionnaire

| Action | Operation | Description |
| --- | --- | --- |
| [Get Questionnaire](actions/get-questionnaire.md) | read |  |
| [List Questionnaires](actions/list-questionnaires.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [List Organization Users](actions/list-organization-users.md) | read |  |

