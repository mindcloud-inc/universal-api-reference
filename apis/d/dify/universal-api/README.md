# <img src="https://images.mindcloud.co/apps/icons/dify_1774455900354.png" alt="Dify logo" width="28" height="28"> Dify: Universal API

Run Dify app conversations, files, annotations, and feedback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dify/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dify.ai
- **Vendor API docs:** https://docs.dify.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App Info](actions/get-app-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-app-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create | Creates a new annotation in Dify. |
| [Delete Annotation](actions/delete-annotation.md) | delete | Deletes an existing annotation from Dify. |
| [List Annotations](actions/list-annotations.md) | read | Retrieves annotations from Dify. |
| [Update Annotation](actions/update-annotation.md) | update | Updates an existing annotation in Dify. |

### Annotation Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Annotation Reply](actions/configure-annotation-reply.md) | update | Updates annotation reply settings in Dify. |

### Annotation Reply Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Annotation Reply Job Status](actions/get-annotation-reply-job-status.md) | read | Retrieves annotation reply job status from Dify. |

### App Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [List App Feedbacks](actions/list-app-feedbacks.md) | read | Retrieves app feedback entries from Dify. |

### App Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Parameters](actions/get-app-parameters.md) | read | Retrieves application parameters from Dify. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Info](actions/get-app-info.md) | read | Retrieves application info from Dify. |
| [Get App Meta](actions/get-app-meta.md) | read | Retrieves application metadata from Dify. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text to Audio](actions/convert-text-to-audio.md) | create | Creates audio from text in Dify. |

### Chat Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Chat Message](actions/send-chat-message.md) | create | Creates a chat message in Dify. |
| [Stop Chat Message Generation](actions/stop-chat-message-generation.md) | update | Stops chat message generation in Dify. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes an existing conversation from Dify. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Dify. |
| [Rename Conversation](actions/rename-conversation.md) | update | Updates a conversation name in Dify. |

### Conversation Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Variables](actions/list-conversation-variables.md) | read | Retrieves conversation variables from Dify. |
| [Update Conversation Variable](actions/update-conversation-variable.md) | update | Updates an existing conversation variable in Dify. |

### End User

| Action | Operation | Description |
| --- | --- | --- |
| [Get End User Info](actions/get-end-user-info.md) | read | Retrieves end-user details from Dify. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a file preview or download from Dify. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Dify. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves conversation messages from Dify. |

### Message Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Message Feedback](actions/submit-message-feedback.md) | create | Creates message feedback in Dify. |

### Suggested Question

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Suggested Questions](actions/get-next-suggested-questions.md) | read | Retrieves suggested questions from Dify. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Audio to Text](actions/convert-audio-to-text.md) | create | Creates a text transcription from audio in Dify. |

### Webapp Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get App WebApp Settings](actions/get-app-webapp-settings.md) | read | Retrieves WebApp settings from Dify. |

### Workflow Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Logs](actions/list-workflow-logs.md) | read | Retrieves workflow logs from Dify. |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Run Detail](actions/get-workflow-run-detail.md) | read | Retrieves workflow run details from Dify. |

