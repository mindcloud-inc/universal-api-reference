# <img src="https://images.mindcloud.co/apps/icons/idq-metg2nr-1774551428911_1774551433490.jpeg" alt="Voiceflow logo" width="28" height="28"> Voiceflow: Universal API

Build, deploy, and manage conversational AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voiceflow/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.voiceflow.com
- **Vendor API docs:** https://docs.voiceflow.com/reference/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Conversation State](actions/get-conversation-state.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/get-conversation-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

## Actions (31)

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Conversation State](actions/delete-conversation-state.md) | delete | Deletes a user's conversation state from Voiceflow. |
| [Get Conversation State](actions/get-conversation-state.md) | read | Retrieves a user's conversation state from Voiceflow. |
| [Interact Non-Stream](actions/interact-non-stream.md) | create | Sends a conversation action to Voiceflow and returns traces. |
| [Update Conversation State](actions/update-conversation-state.md) | update | Updates a user's conversation state in Voiceflow. |
| [Update Conversation Variables](actions/update-conversation-variables.md) | update | Updates a user's conversation variables in Voiceflow. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a knowledge base document in Voiceflow. |
| [Get Document](actions/get-document.md) | read | Retrieves a knowledge base document from Voiceflow. |
| [Search Documents](actions/search-documents.md) | read | Finds knowledge base documents in Voiceflow. |
| [Upload Table Document](actions/upload-table-document.md) | create | Uploads a table document to Voiceflow's knowledge base. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Replace Document](actions/replace-document.md) | update | Replaces a knowledge base document in Voiceflow. |
| [Update Chunk Metadata](actions/update-chunk-metadata.md) | update | Updates chunk metadata in Voiceflow's knowledge base. |
| [Update Document Metadata](actions/update-document-metadata.md) | update | Updates document metadata in Voiceflow's knowledge base. |

### Knowledge Base Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes a knowledge base document from Voiceflow. |

### Project Export

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Project](actions/fetch-project.md) | read | Retrieves exported project files from Voiceflow. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Emit Session Event](actions/emit-session-event.md) | create | Sends an event to an active Voiceflow session. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a transcript and its results from Voiceflow. |

### Transcript Evaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcript Evaluation](actions/create-transcript-evaluation.md) | create | Creates a new transcript evaluation in Voiceflow. |

### Transcript Evaluation List

| Action | Operation | Description |
| --- | --- | --- |
| [List Evaluations](actions/list-evaluations.md) | read | Retrieves all transcript evaluations from Voiceflow. |

### Transcript Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcript Property](actions/create-transcript-property.md) | create | Creates a new transcript property in Voiceflow. |
| [Get Transcript Property](actions/get-transcript-property.md) | read | Retrieves a transcript property from Voiceflow. |

### Transcript Property Value

| Action | Operation | Description |
| --- | --- | --- |
| [Set Transcript Property Value](actions/set-transcript-property-value.md) | create | Sets a transcript property value in Voiceflow. |

### Transcript Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Transcripts](actions/search-transcripts.md) | read | Finds transcripts in Voiceflow by project criteria. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transcript](actions/delete-transcript.md) | delete | Deletes an existing transcript from Voiceflow. |
| [Delete Transcript Evaluation](actions/delete-transcript-evaluation.md) | delete | Deletes an existing transcript evaluation from Voiceflow. |
| [Delete Transcript Property](actions/delete-transcript-property.md) | delete | Deletes an existing transcript property from Voiceflow. |
| [Delete Transcript Property Value](actions/delete-transcript-property-value.md) | delete | Deletes a transcript property value from Voiceflow. |
| [End Transcript](actions/end-transcript.md) | update | Marks a Voiceflow transcript as complete. |
| [Get Transcript Evaluation](actions/get-transcript-evaluation.md) | read | Retrieves a transcript evaluation from Voiceflow. |
| [List Transcript Property Values](actions/list-transcript-property-values.md) | read | Retrieves transcript property values from Voiceflow. |
| [Update Transcript Evaluation](actions/update-transcript-evaluation.md) | update | Updates an existing transcript evaluation in Voiceflow. |
| [Update Transcript Property](actions/update-transcript-property.md) | update | Updates an existing transcript property in Voiceflow. |

