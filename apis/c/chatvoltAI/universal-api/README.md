# <img src="https://images.mindcloud.co/apps/icons/chatvolt-ai-icon-source_1776085990157.png" alt="Chatvolt AI logo" width="28" height="28"> Chatvolt AI: Universal API

Manage Chatvolt agents, conversations, contacts, dispatches, datastores, artifacts, CRM workflows, and messaging endpoints through the official Chatvolt API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatvoltAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 107
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chatvolt.ai
- **Vendor API docs:** https://docs.chatvolt.ai/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/contacts-get.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/contacts-get/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (107)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tool](actions/agents-tools-delete.md) | delete | Deletes a tool from Chatvolt AI. |
| [Get Tools](actions/agents-tools-get.md) | read | Retrieves tools from Chatvolt AI. |
| [Update Tool](actions/agents-tools-patch.md) | update | Updates a tool in Chatvolt AI. |
| [Create Tool](actions/agents-tools-post.md) | create | Creates a tool in Chatvolt AI. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Dispatch](actions/dispatches-create.md) | update | Creates a dispatch in Chatvolt AI, or updates an existing one. |
| [Delete Scheduled Dispatch](actions/dispatches-delete.md) | delete | Deletes a scheduled Dispatch from Chatvolt AI. |
| [List Dispatches](actions/dispatches-get.md) | read | Retrieves dispatches from Chatvolt AI. |
| [Populate Dispatch Queue](actions/dispatches-populate-queue.md) | create | Populates a dispatch queue in Chatvolt AI. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/artifacts-categories-create.md) | create | Creates a category in Chatvolt AI. |
| [Delete Category](actions/artifacts-categories-delete.md) | delete | Deletes a category from Chatvolt AI. |
| [Get Category](actions/artifacts-categories-get.md) | read | Retrieves a category from Chatvolt AI. |
| [List Categories](actions/artifacts-categories-list.md) | read | Retrieves categories from Chatvolt AI. |
| [Update Category](actions/artifacts-categories-update.md) | update | Updates a category in Chatvolt AI. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Contact](actions/contacts-create.md) | update | Creates a contact in Chatvolt AI, or updates an existing one. |
| [List Contacts](actions/contacts-get.md) | read | Retrieves contacts from Chatvolt AI. |
| [Get Contact by ID](actions/dispatches-contacts-get-by-id.md) | read | Retrieves a contact from Chatvolt AI. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Assign to User](actions/conversation-assign.md) | update | Assigns a conversation to a user in Chatvolt AI. |
| [Delete Conversation](actions/conversation-delete-conversation.md) | delete | Deletes a conversation from Chatvolt AI. |
| [Get Conversation By Id](actions/conversation-get-by-id.md) | read | Retrieves a conversation from Chatvolt AI. |
| [List Conversations by Date](actions/conversation-list-by-date.md) | read | Retrieves conversations by date from Chatvolt AI. |
| [Enable/Disable AI for Conversation](actions/conversation-set-ai-enabled.md) | update | Enables or disables AI for a conversation in Chatvolt AI. |
| [Set Priority](actions/conversation-set-priority.md) | update | Sets a conversation priority in Chatvolt AI. |
| [Update Status](actions/conversation-update-status.md) | update | Updates a conversation status in Chatvolt AI. |
| [Delete CRM Conversation Log](actions/crm-conversation-log-delete-crm-conversation-log.md) | delete | Deletes an existing CRM conversation log from Chatvolt AI. |
| [Get CRM Conversation Log by ID](actions/crm-conversation-log-get-log-by-id.md) | read | Retrieves a CRM conversation log from Chatvolt AI. |
| [List CRM Conversation Logs](actions/crm-conversation-log-list-crm-conversation-logs.md) | read | Retrieves CRM conversation logs from Chatvolt AI. |
| [Partially Update CRM Conversation Log](actions/crm-conversation-log-partially-update-crm-conversation-log.md) | update | Partially updates a CRM conversation log in Chatvolt AI. |
| [Update CRM Conversation Log](actions/crm-conversation-log-update-crm-conversation-log.md) | update | Updates an existing CRM conversation log in Chatvolt AI. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Custom Variable](actions/conversation-delete-variable.md) | delete | Deletes a custom variable from Chatvolt AI. |
| [Get One Custom Variable](actions/conversation-get-one-variable.md) | read | Retrieves a custom variable from Chatvolt AI. |
| [Get All Custom Variables](actions/conversation-get-variables.md) | read | Retrieves custom variables from Chatvolt AI. |
| [Create/Update Custom Variable](actions/conversation-upsert-variable.md) | update | Creates a custom variable in Chatvolt AI, or updates an existing one. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create Datasource](actions/datasources-create.md) | create | Creates a datasource in Chatvolt AI. |
| [Delete Datasource](actions/datasources-delete.md) | delete | Deletes a datasource from Chatvolt AI. |
| [Get Datasource](actions/datasources-get.md) | read | Retrieves a datasource from Chatvolt AI. |
| [List Datasources](actions/datasources-list.md) | read | Retrieves datasources from Chatvolt AI. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Datastore](actions/datastores-create.md) | create | Creates a datastore in Chatvolt AI. |
| [Delete Datastore](actions/datastores-delete.md) | delete | Deletes a datastore from Chatvolt AI. |
| [Get Datastore](actions/datastores-get.md) | read | Retrieves a datastore from Chatvolt AI. |
| [List Datastores](actions/datastores-list.md) | read | Retrieves datastores from Chatvolt AI. |
| [Query Datastore](actions/datastores-query.md) | create | Queries a datastore in Chatvolt AI. |
| [Update Datastore](actions/datastores-update.md) | update | Updates a datastore in Chatvolt AI. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Artifacts](actions/artifacts-bulk-delete.md) | delete | Deletes artifacts from Chatvolt AI. |
| [Create Artifact](actions/artifacts-create.md) | create | Creates an artifact in Chatvolt AI. |
| [Delete/Toggle Artifact](actions/artifacts-delete.md) | delete | Deletes an artifact from Chatvolt AI, or toggles its active status. |
| [Get Artifact](actions/artifacts-get.md) | read | Retrieves an artifact from Chatvolt AI. |
| [List Artifacts](actions/artifacts-list.md) | read | Retrieves artifacts from Chatvolt AI. |
| [Search Artifacts](actions/artifacts-search.md) | read | Searches artifacts in Chatvolt AI. |
| [Update Artifact](actions/artifacts-update.md) | update | Updates an artifact in Chatvolt AI. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Media](actions/artifacts-media-delete.md) | delete | Deletes a media from Chatvolt AI. |
| [List Media](actions/artifacts-media-list.md) | read | Retrieves media from Chatvolt AI. |
| [Update Media](actions/artifacts-media-update.md) | update | Updates a media in Chatvolt AI. |
| [Upload Media](actions/artifacts-media-upload.md) | create | Uploads media to Chatvolt AI. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Unlink Contact from Dispatch](actions/dispatches-contacts-link-delete.md) | delete | Unlinks a contact from a dispatch in Chatvolt AI. |
| [Get Contact Links](actions/dispatches-contacts-link-get.md) | read | Retrieves contact links from Chatvolt AI. |
| [Link Contact to Dispatch](actions/dispatches-contacts-link-post.md) | create | Links a contact to a dispatch in Chatvolt AI. |
| [Delete a Contact List](actions/dispatches-contacts-lists-delete.md) | delete | Deletes a contact list from Chatvolt AI. |
| [Get Contact Lists](actions/dispatches-contacts-lists-get.md) | read | Retrieves contact lists from Chatvolt AI. |
| [Create or Update a Contact List](actions/dispatches-contacts-lists-post.md) | update | Creates a contact list in Chatvolt AI, or updates an existing one. |
| [Edit Contact List](actions/dispatches-contacts-lists-put.md) | update | Updates an existing contact list in Chatvolt AI. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messages](actions/conversation-get-messages.md) | read | Retrieves messages from Chatvolt AI. |
| [Get one Message](actions/conversation-get-one-message.md) | read | Retrieves a message from Chatvolt AI. |
| [Register Message in Context](actions/conversation-message-register.md) | create | Registers a message in conversation context in Chatvolt AI. |
| [Send Message by Channel](actions/conversation-send-message.md) | create | Sends a message by channel through Chatvolt AI. |
| [Send SMS Message](actions/twilio-send-message.md) | create | Sends an SMS message through Chatvolt AI. |
| [Location Request](actions/whatsapp-location-request.md) | create | Sends a location request through Chatvolt AI. |
| [Send Buttons](actions/whatsapp-send-buttons.md) | create | Sends interactive buttons through Chatvolt AI. |
| [Send Contact](actions/whatsapp-send-contact.md) | create | Sends a contact message through Chatvolt AI. |
| [Send CTA](actions/whatsapp-send-cta.md) | create | Sends an interactive CTA through Chatvolt AI. |
| [Send List](actions/whatsapp-send-lists.md) | create | Sends an interactive list through Chatvolt AI. |
| [Send Location](actions/whatsapp-send-location.md) | create | Sends a location message through Chatvolt AI. |
| [Send WhatsApp Message](actions/zapi-zapi-send-whatsapp-message.md) | create | Sends a whatsApp Message through Chatvolt AI. |
| [Send a message through the Zapper integration](actions/zapper-send-message.md) | create | Sends an a message through the Zapper integration through Chatvolt AI. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/conversation-create-note.md) | create | Creates a note in Chatvolt AI. |
| [Delete Note](actions/conversation-delete-note.md) | delete | Deletes a note from Chatvolt AI. |
| [Get Notes](actions/conversation-get-notes.md) | read | Retrieves notes from Chatvolt AI. |
| [Update Note](actions/conversation-update-note.md) | update | Updates a note in Chatvolt AI. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Number to Whitelist](actions/agents-add-whitelist.md) | create | Adds a whitelist number in Chatvolt AI. |
| [Delete Agent Blacklist Entry](actions/agents-delete-agent-blacklist-by-id.md) | delete | Deletes an agent blacklist entry from Chatvolt AI. |
| [Delete Number from Whitelist](actions/agents-delete-whitelist.md) | delete | Deletes a whitelist number from Chatvolt AI. |
| [Get All Blacklist Entries](actions/agents-get-agent-blacklist.md) | read | Retrieves agent blacklist entries from Chatvolt AI. |
| [Get Agent Blacklist by Agent ID](actions/agents-get-agent-blacklist-by-id.md) | read | Retrieves agent blacklist entries from Chatvolt AI. |
| [Get Whitelist Numbers](actions/agents-get-whitelist.md) | read | Retrieves whitelist numbers from Chatvolt AI. |
| [Update Number in Whitelist](actions/agents-patch-whitelist.md) | update | Updates a whitelist number in Chatvolt AI. |
| [Add to Agent Blacklist](actions/agents-post-agent-blacklist.md) | create | Adds an agent blacklist entry in Chatvolt AI. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Scenario](actions/crm-scenario-create-scenario.md) | create | Creates a new CRM scenario in Chatvolt AI. |
| [Delete CRM Scenario](actions/crm-scenario-delete-scenario.md) | delete | Deletes an existing CRM scenario from Chatvolt AI. |
| [Remove Conversation from CRM Scenario](actions/crm-scenario-delete-scenario-conversation.md) | delete | Removes a conversation from a CRM scenario in Chatvolt AI. |
| [List Scenario Conversations](actions/crm-scenario-list-scenario-conversations.md) | read | Retrieves CRM scenario conversations from Chatvolt AI. |
| [List CRM Scenarios](actions/crm-scenario-list-scenarios.md) | read | Retrieves CRM scenarios from Chatvolt AI. |
| [Update CRM Scenario](actions/crm-scenario-update-scenario.md) | update | Updates an existing CRM scenario in Chatvolt AI. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mercado Livre Products](actions/mercadolivre-get-products.md) | read | Retrieves Mercado Livre products from Chatvolt AI. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/agents-create.md) | create | Creates an agent in Chatvolt AI. |
| [Delete Agent](actions/agents-delete.md) | delete | Deletes an agent from Chatvolt AI. |
| [Get Agent](actions/agents-get.md) | read | Retrieves an agent from Chatvolt AI. |
| [Agent Query](actions/agents-query.md) | create | Sends a query to an agent in Chatvolt AI. |
| [Update Agent](actions/agents-update.md) | update | Updates an agent in Chatvolt AI. |
| [Enable/Disable Agent Integration](actions/agents-webhook.md) | update | Enables or disables an agent integration in Chatvolt AI. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation to CRM Step](actions/crm-step-add-step-conversation.md) | create | Adds a conversation to a CRM step in Chatvolt AI. |
| [Create CRM Step](actions/crm-step-create-step.md) | create | Creates a new CRM step in Chatvolt AI. |
| [Delete CRM Step](actions/crm-step-delete-step.md) | delete | Deletes an existing CRM step from Chatvolt AI. |
| [List CRM Steps](actions/crm-step-list-steps.md) | read | Retrieves CRM steps from Chatvolt AI. |
| [Move Conversation to CRM Step](actions/crm-step-move-step.md) | update | Moves a conversation to a CRM step in Chatvolt AI. |
| [Update CRM Step](actions/crm-step-update-step.md) | update | Updates an existing CRM step in Chatvolt AI. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meta Template](actions/whatsapp-create-template.md) | create | Creates a meta Template in Chatvolt AI. |
| [List Meta Templates](actions/whatsapp-list-templates.md) | read | Retrieves meta Templates from Chatvolt AI. |
| [WhatsApp Template Message](actions/whatsapp-template-message.md) | create | Sends a WhatsApp template message through Chatvolt AI. |

