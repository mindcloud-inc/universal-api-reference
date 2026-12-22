# <img src="https://images.mindcloud.co/apps/icons/logo_1775645339187.jpeg" alt="Chaindesk logo" width="28" height="28"> Chaindesk: Universal API

Manage AI agents, knowledge bases, and support conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chaindesk/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chaindesk.ai
- **Vendor API docs:** https://docs.chaindesk.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Conversations](actions/list-conversations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Chaindesk. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Chaindesk. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an existing agent from Chaindesk. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from your Chaindesk workspace. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Chaindesk. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Chaindesk. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Chaindesk workspace. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Conversations](actions/list-agent-conversations.md) | read | Retrieves conversations for an agent in Chaindesk. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from your Chaindesk workspace. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text Datasource](actions/create-text-datasource.md) | create | Creates a text datasource in Chaindesk. |
| [Create Web Page Datasource](actions/create-web-page-datasource.md) | create | Creates a web page datasource in Chaindesk. |
| [Get Datasource](actions/get-datasource.md) | read | Retrieves an existing datasource from Chaindesk. |
| [List Datasources](actions/list-datasources.md) | read | Retrieves datasources from your Chaindesk workspace. |
| [List Datastore Datasources](actions/list-datastore-datasources.md) | read | Retrieves datasources for a datastore in Chaindesk. |

### Datastore

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pinecone Datastore](actions/create-pinecone-datastore.md) | create | Creates a Pinecone datastore in Chaindesk. |
| [Create Qdrant Datastore](actions/create-qdrant-datastore.md) | create | Creates a Qdrant datastore in Chaindesk. |
| [Create S3 Datastore](actions/create-s3-datastore.md) | create | Creates an S3 datastore in Chaindesk. |
| [Delete Datastore](actions/delete-datastore.md) | delete | Deletes an existing datastore from Chaindesk. |
| [Get Datastore](actions/get-datastore.md) | read | Retrieves an existing datastore from Chaindesk. |
| [List Datastores](actions/list-datastores.md) | read | Retrieves datastores from your Chaindesk workspace. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Chaindesk. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your Chaindesk workspace. |

### Mail Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mail Inbox](actions/create-mail-inbox.md) | create | Creates a mail inbox in Chaindesk. |
| [Delete Mail Inbox](actions/delete-mail-inbox.md) | delete | Deletes a mail inbox from Chaindesk. |
| [Get Mail Inbox](actions/get-mail-inbox.md) | read | Retrieves a mail inbox from Chaindesk. |
| [List Mail Inboxes](actions/list-mail-inboxes.md) | read | Retrieves mail inboxes from your Chaindesk workspace. |
| [Update Mail Inbox](actions/update-mail-inbox.md) | update | Updates a mail inbox in Chaindesk. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Agent Conversation](actions/continue-agent-conversation.md) | create | Sends a follow-up query in a Chaindesk conversation. |
| [Get Conversation Messages](actions/get-conversation-messages.md) | read | Retrieves messages from a Chaindesk conversation. |
| [Query Agent](actions/query-agent.md) | create | Sends a query to an agent in Chaindesk. |

