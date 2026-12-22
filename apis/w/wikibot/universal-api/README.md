# <img src="https://images.mindcloud.co/apps/icons/logo-wikibot_1776462274429.png" alt="Wikibot logo" width="28" height="28"> Wikibot: Universal API

Wikibot provides AI agents for support and sales, with API actions for asking the bot questions, searching and managing its knowledge base, configuring webhooks, listing agents, and anonymizing or deanonymizing text.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wikibot/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wikibot.pro
- **Vendor API docs:** https://wikibot.pro/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents](actions/list-agents.md) | read | Retrieves bot agents from Wikibot. |

### Anonymized Text

| Action | Operation | Description |
| --- | --- | --- |
| [Anonymize Text](actions/anonymize-text.md) | create | Anonymizes text in Wikibot. |

### Bot Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Ask Question](actions/ask-question.md) | create | Creates a bot answer in Wikibot. |
| [Ask Question With Query Parameters](actions/ask-question-with-query-parameters.md) | read | Retrieves a bot answer from Wikibot with query parameters. |

### Deanonymized Text

| Action | Operation | Description |
| --- | --- | --- |
| [Deanonymize Text](actions/deanonymize-text.md) | create | Deanonymizes text in Wikibot. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a new knowledge base in Wikibot. |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read | Retrieves knowledge base details from Wikibot. |

### Knowledge Base Article

| Action | Operation | Description |
| --- | --- | --- |
| [Search Knowledge Base](actions/search-knowledge-base.md) | read | Finds knowledge base articles in Wikibot by search query. |

### Knowledge Base Document

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Knowledge Base Document](actions/upload-knowledge-base-document.md) | create | Uploads a knowledge base document to Wikibot. |

### Webhook Url

| Action | Operation | Description |
| --- | --- | --- |
| [Set Webhook URL](actions/set-webhook-url.md) | update | Updates the webhook URL in Wikibot. |

