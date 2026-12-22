# <img src="https://images.mindcloud.co/apps/icons/blip-icon_1775483567814.png" alt="Blip logo" width="28" height="28"> Blip: Universal API

BLiP is a conversational platform for building, operating, and analyzing bots, tickets, contacts, threads, and related messaging workflows over the BLiP command API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blip/latest
- **Category:** Communication / Team Messaging
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blip.ai/
- **Vendor API docs:** https://docs.blip.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blip/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Blip. |
| [Ping](actions/ping.md) | read | Retrieves a ping response from Blip. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Blip. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Blip. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Blip. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Blip. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Last Messages](actions/list-last-messages.md) | read | Retrieves recent messages from Blip. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Blip. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Blip. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Blip. |
| [Store Custom Document](actions/store-custom-document.md) | create | Creates a custom document in Blip. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Attendants](actions/list-attendants.md) | read | Retrieves attendants from Blip. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Distribution List](actions/create-distribution-list.md) | create | Creates a distribution list in Blip. |
| [Delete Distribution List](actions/delete-distribution-list.md) | delete | Deletes a distribution list from Blip. |
| [List Distribution Lists](actions/list-distribution-lists.md) | read | Retrieves distribution lists from Blip. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Logged Messages](actions/list-logged-messages.md) | read | Retrieves logged messages from Blip. |
| [Toggle Message and Notification Logs](actions/toggle-message-and-notification-logs.md) | update | Updates message and notification log settings in Blip. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Associate Answer to Intent](actions/associate-answer-to-intent.md) | create | Associates an answer with an intent in Blip. |
| [Associate Question to Intent](actions/associate-question-to-intent.md) | create | Associates a question with an intent in Blip. |
| [Create Entity](actions/create-entity.md) | create | Creates an entity in Blip. |
| [Create Intent](actions/create-intent.md) | create | Creates an intent in Blip. |
| [Delete Answer from Intent](actions/delete-answer-from-intent.md) | delete | Deletes an answer from an intent in Blip. |
| [Delete Question from Intent](actions/delete-question-from-intent.md) | delete | Deletes a question from an intent in Blip. |
| [Get Entity](actions/get-entity.md) | read | Retrieves an entity from Blip. |
| [Get Intent](actions/get-intent.md) | read | Retrieves an intent from Blip. |
| [List Entities](actions/list-entities.md) | read | Retrieves entities from Blip. |
| [List Intent Answers](actions/list-intent-answers.md) | read | Retrieves answers for an intent in Blip. |
| [List Intent Questions](actions/list-intent-questions.md) | read | Retrieves questions for an intent in Blip. |
| [List Intents](actions/list-intents.md) | read | Retrieves intents from Blip. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Dashboard Detail](actions/get-call-dashboard-detail.md) | read | Retrieves call dashboard details from Blip. |
| [Get Call Dashboard Summary](actions/get-call-dashboard-summary.md) | read | Retrieves a call dashboard summary from Blip. |
| [Get Call Reject Reasons](actions/get-call-reject-reasons.md) | read | Retrieves call reject reasons from Blip. |
| [List Analysis](actions/list-analysis.md) | read | Retrieves recent analysis from Blip. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduling](actions/cancel-scheduling.md) | delete | Cancels a scheduling in Blip. |
| [Create Scheduling](actions/create-scheduling.md) | create | Creates a message scheduling in Blip. |
| [Get Scheduled Message](actions/get-scheduled-message.md) | read | Retrieves a scheduled message from Blip. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Blip. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Closed Tickets](actions/list-closed-tickets.md) | read | Retrieves closed tickets from Blip. |
| [List Open Tickets](actions/list-open-tickets.md) | read | Retrieves open tickets from Blip. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Blip. |

