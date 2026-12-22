# <img src="https://images.mindcloud.co/apps/icons/next-icon_1775742754106.png" alt="NEXT logo" width="28" height="28"> NEXT: Universal API

NEXT lets you query and create customer-feedback data within your teamspace, including accounts, highlights, playlists, projects, recordings, AI artifacts, automations, integrations, tags, users, views, and related tenant resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nEXT/latest
- **Category:** Support / Customer Success
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nextapp.co/
- **Vendor API docs:** https://developer.nextapp.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nEXT/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in NEXT. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing account from NEXT. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from NEXT. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from NEXT. |
| [Search Accounts](actions/search-accounts.md) | read | Finds accounts in NEXT by search term. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in NEXT. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in NEXT. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from NEXT. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from NEXT. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from NEXT. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in NEXT. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Prompt Template](actions/create-ai-prompt-template.md) | create | Creates a new AI prompt template in NEXT. |
| [Delete AI Prompt Template](actions/delete-ai-prompt-template.md) | delete | Deletes an existing AI prompt template from NEXT. |
| [Get AI Prompt Template](actions/get-ai-prompt-template.md) | read | Retrieves an AI prompt template from NEXT. |
| [List AI Prompt Templates](actions/list-ai-prompt-templates.md) | read | Retrieves AI prompt templates from NEXT. |
| [Update AI Prompt Template](actions/update-ai-prompt-template.md) | update | Updates an existing AI prompt template in NEXT. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Thread](actions/create-ai-thread.md) | create | Creates a new AI thread in NEXT. |
| [Delete AI Thread](actions/delete-ai-thread.md) | delete | Deletes an existing AI thread from NEXT. |
| [Get AI Thread](actions/get-ai-thread.md) | read | Retrieves an AI thread from NEXT. |
| [List AI Threads](actions/list-ai-threads.md) | read | Retrieves AI threads from NEXT. |
| [Update AI Thread](actions/update-ai-thread.md) | update | Updates an existing AI thread in NEXT. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Query](actions/create-ai-query.md) | create | Creates a new AI query in NEXT. |
| [Delete AI Query](actions/delete-ai-query.md) | delete | Deletes an existing AI query from NEXT. |
| [Get AI Query](actions/get-ai-query.md) | read | Retrieves an AI query from NEXT. |
| [Update AI Query](actions/update-ai-query.md) | update | Updates an existing AI query in NEXT. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Rule](actions/create-ai-rule.md) | create | Creates a new AI rule in NEXT. |
| [Delete AI Rule](actions/delete-ai-rule.md) | delete | Deletes an existing AI rule from NEXT. |
| [Get AI Rule](actions/get-ai-rule.md) | read | Retrieves an AI rule from NEXT. |
| [List AI Rules](actions/list-ai-rules.md) | read | Retrieves AI rules from NEXT. |
| [Update AI Rule](actions/update-ai-rule.md) | update | Updates an existing AI rule in NEXT. |

