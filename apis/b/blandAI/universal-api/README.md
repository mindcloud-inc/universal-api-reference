# <img src="https://images.mindcloud.co/apps/icons/f1ge6j4w-400x400_1773799717101.jpeg" alt="Bland AI logo" width="28" height="28"> Bland AI: Universal API

Manage Bland AI calls, prompts, pathways, and numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blandAI/latest
- **Category:** Communication / Video Communications
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bland.ai
- **Vendor API docs:** https://docs.bland.ai/api-v1/post/calls

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Account Details](actions/account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Account Details](actions/account-details.md) | read | Retrieves account details from your Bland AI account. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch](actions/create-batch.md) | create | Creates a new call batch in Bland AI. |
| [Get Batch](actions/get-batch.md) | read | Retrieves a batch from your Bland AI account. |
| [List Batches](actions/list-batches.md) | read | Retrieves batches from your Bland AI account. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Call With AI](actions/analyze-call-with-ai.md) | read | Retrieves AI analysis for a call in Bland AI. |
| [Call Details](actions/call-details.md) | read | Retrieves call details from your Bland AI account. |
| [Get Corrected Transcripts](actions/get-corrected-transcripts.md) | read | Retrieves corrected transcripts for a call in Bland AI. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from your Bland AI account. |
| [Send Call](actions/send-call.md) | create | Creates a new call in Bland AI. |
| [Send Call Using Pathways (Simple)](actions/send-call-using-pathways-simple.md) | create | Creates a pathway-based call in Bland AI. |
| [Send Call With Task (Simple)](actions/send-call-with-task-simple.md) | create | Creates a task-based call in Bland AI. |

### Citation Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Create Citation Schema](actions/create-citation-schema.md) | create | Creates a new citation schema in Bland AI. |
| [Get Citation Schema](actions/get-citation-schema.md) | read |  |
| [List Citation Schemas](actions/list-citation-schemas.md) | read | Retrieves citation schemas from your Bland AI account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Find Contact](actions/find-contact.md) | read | Finds a contact in Bland AI. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from your Bland AI account. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Bland AI account. |
| [Resolve Contact](actions/resolve-contact.md) | create | Finds or creates a contact in Bland AI. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Bland AI. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Chat With Knowledge Base](actions/chat-with-knowledge-base.md) | read | Chats with a knowledge base in Bland AI. |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a new knowledge base in Bland AI. |
| [Discover Sitemap URLs](actions/discover-sitemap-urls.md) | read | Retrieves sitemap URLs from a website in Bland AI. |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read | Retrieves a knowledge base from Bland AI. |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read | Retrieves knowledge bases from your Bland AI account. |
| [Scrape Websites](actions/scrape-websites.md) | create | Scrapes websites into a knowledge base in Bland AI. |
| [Update Knowledge Base](actions/update-knowledge-base.md) | update | Updates an existing knowledge base in Bland AI. |
| [Upload Text](actions/upload-text.md) | create | Uploads text to a knowledge base in Bland AI. |

### Pathway

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pathway](actions/create-pathway.md) | create | Creates a new pathway in Bland AI. |
| [Get All Pathways Information](actions/get-all-pathways-information.md) | read | Retrieves pathways from your Bland AI account. |
| [Get Single Pathway Information](actions/get-single-pathway-information.md) | read | Retrieves a pathway from your Bland AI account. |
| [Update Pathway](actions/update-pathway.md) | update | Updates an existing pathway in Bland AI. |

### Pathway Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pathway Version](actions/create-pathway-version.md) | create | Creates a new pathway version in Bland AI. |
| [List Pathway Versions](actions/list-pathway-versions.md) | read | Retrieves pathway versions from Bland AI. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Numbers](actions/list-numbers.md) | read | Retrieves inbound numbers from your Bland AI account. |
| [Number Details](actions/number-details.md) | read | Retrieves inbound number details from Bland AI. |
| [Purchase Phone Number](actions/purchase-phone-number.md) | create | Purchases a phone number in Bland AI. |
| [Update Inbound Number Details](actions/update-inbound-number-details.md) | update | Updates inbound number details in Bland AI. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a new prompt in Bland AI. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from your Bland AI account. |
| [Prompt Details](actions/prompt-details.md) | read | Retrieves prompt details from your Bland AI account. |

