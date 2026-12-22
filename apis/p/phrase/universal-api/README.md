# <img src="https://images.mindcloud.co/apps/icons/phrase_1774983599151.png" alt="Phrase logo" width="28" height="28"> Phrase: Universal API

Manage Phrase Strings projects, locales, keys, and translations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/phrase/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://phrase.com
- **Vendor API docs:** https://developers.phrase.com/en/api/strings/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phrase/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves a single account from Phrase. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of accounts from Phrase. |

### Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Keys](actions/list-keys.md) | read | Retrieves translation keys for a project from Phrase. |

### Locale

| Action | Operation | Description |
| --- | --- | --- |
| [List Locales](actions/list-locales.md) | read | Retrieves locales for a project from Phrase. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a single project from Phrase. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Phrase. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [List Translations](actions/list-translations.md) | read | Retrieves translations for a project from Phrase. |

