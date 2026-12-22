# <img src="https://images.mindcloud.co/apps/icons/cropped-markupai-favicon-32x32_1774459129220.png" alt="Markup AI logo" width="28" height="28"> Markup AI: Universal API

Check content against style guides and rewrite copy to match brand, tone, and terminology.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/markupAI/latest
- **Category:** Marketing
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://markup.ai/
- **Vendor API docs:** https://docs.markup.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Style Guides](actions/list-style-guides.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/markupAI/actions/list-style-guides/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a new terminology domain in Markup AI. |
| [Create Style Guide](actions/create-style-guide.md) | create | Creates a new style guide in Markup AI. |
| [Create Term](actions/create-term.md) | create | Creates a new term in Markup AI. |
| [Create Term Set](actions/create-term-set.md) | create | Creates a new term set in Markup AI. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing terminology domain from Markup AI. |
| [Delete Style Guide](actions/delete-style-guide.md) | delete | Deletes an existing style guide from Markup AI. |
| [Delete Term](actions/delete-term.md) | delete | Deletes an existing term from Markup AI. |
| [Delete Term Set](actions/delete-term-set.md) | delete | Deletes an existing term set from Markup AI. |
| [Get Domain](actions/get-domain.md) | read | Retrieves terminology domain details from Markup AI. |
| [Get Style Guide](actions/get-style-guide.md) | read | Retrieves style guide details from Markup AI. |
| [Get Term](actions/get-term.md) | read | Retrieves term details from Markup AI. |
| [Get Term Set](actions/get-term-set.md) | read | Retrieves term set details from Markup AI. |
| [List Domains](actions/list-domains.md) | read | Retrieves terminology domains from Markup AI. |
| [List Style Guides](actions/list-style-guides.md) | read | Retrieves style guides from Markup AI. |
| [List Term Sets](actions/list-term-sets.md) | read | Retrieves term sets from Markup AI. |
| [Search Terminology](actions/search-terminology.md) | read | Finds terminology in Markup AI by search term. |
| [Update Domain](actions/update-domain.md) | update | Updates an existing terminology domain in Markup AI. |
| [Update Style Guide](actions/update-style-guide.md) | update | Updates an existing style guide in Markup AI. |
| [Update Term](actions/update-term.md) | update | Updates an existing term in Markup AI. |
| [Update Term Set](actions/update-term-set.md) | update | Updates an existing term set in Markup AI. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Style Check](actions/create-style-check.md) | create | Creates a style check in Markup AI. |
| [Create Style Rewrite](actions/create-style-rewrite.md) | create | Creates a style rewrite in Markup AI. |
| [Create Style Suggestion](actions/create-style-suggestion.md) | create | Creates a style suggestion in Markup AI. |
| [Get Style Check](actions/get-style-check.md) | read | Retrieves style check results from Markup AI. |
| [Get Style Rewrite](actions/get-style-rewrite.md) | read | Retrieves style rewrite results from Markup AI. |
| [Get Style Suggestion](actions/get-style-suggestion.md) | read | Retrieves style suggestion results from Markup AI. |

