# <img src="https://images.mindcloud.co/apps/icons/simple-localize_1775504684082.png" alt="SimpleLocalize logo" width="28" height="28"> SimpleLocalize: Universal API

Manage translations, languages, keys, and localization workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleLocalize/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simplelocalize.io
- **Vendor API docs:** https://simplelocalize.io/docs/api/get-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Details](actions/get-project-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Activity](actions/list-project-activity.md) | read | Retrieves project activity from SimpleLocalize. |
| [List Project Activity Changes](actions/list-project-activity-changes.md) | read | Retrieves project activity changes from SimpleLocalize. |

### Auto-translation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Translate Text](actions/auto-translate-text.md) | create | Creates an auto-translation job for text in SimpleLocalize. |
| [Create Auto-Translation Jobs](actions/create-auto-translation-jobs.md) | create | Creates auto-translation jobs in SimpleLocalize. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from SimpleLocalize. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from SimpleLocalize. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in SimpleLocalize. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from SimpleLocalize. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from SimpleLocalize. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from SimpleLocalize. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in SimpleLocalize. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in SimpleLocalize. |
| [Get Environment Status](actions/get-environment-status.md) | read | Retrieves environment status from SimpleLocalize. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from SimpleLocalize. |
| [Publish Translations](actions/publish-translations.md) | update | Publishes translations to an environment in SimpleLocalize. |

### Export Job

| Action | Operation | Description |
| --- | --- | --- |
| [Export Translations](actions/export-translations.md) | read | Exports translations from SimpleLocalize as files. |

### Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Import Translations](actions/import-translations.md) | create | Imports translations from a file into SimpleLocalize. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Create Language](actions/create-language.md) | create | Creates a new language in SimpleLocalize. |
| [Delete Language](actions/delete-language.md) | delete | Deletes an existing language from SimpleLocalize. |
| [Get Language](actions/get-language.md) | read | Retrieves a language from SimpleLocalize. |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from SimpleLocalize. |
| [Update Language](actions/update-language.md) | update | Updates an existing language in SimpleLocalize. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves project details from SimpleLocalize. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in SimpleLocalize. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from SimpleLocalize. |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves project tags from SimpleLocalize. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in SimpleLocalize. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [List Translations](actions/list-translations.md) | read | Retrieves translations from SimpleLocalize. |
| [Update Translation](actions/update-translation.md) | update | Updates a single translation in SimpleLocalize. |
| [Update Translations in Bulk](actions/update-translations-in-bulk.md) | update | Updates translations in bulk in SimpleLocalize. |

### Translation Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create Translation Key](actions/create-translation-key.md) | create | Creates a new translation key in SimpleLocalize. |
| [Create Translation Keys in Bulk](actions/create-translation-keys-in-bulk.md) | create | Creates translation keys in bulk in SimpleLocalize. |
| [Delete Translation Key](actions/delete-translation-key.md) | delete | Deletes a translation key from SimpleLocalize. |
| [Get Translation Key Details](actions/get-translation-key-details.md) | read | Retrieves translation key details from SimpleLocalize. |
| [List Translation Keys](actions/list-translation-keys.md) | read | Retrieves translation keys from SimpleLocalize without metadata. |
| [List Translation Keys V2](actions/list-translation-keys-v2.md) | read | Retrieves translation keys from SimpleLocalize without metadata. |
| [List Translation Keys With Metadata](actions/list-translation-keys-with-metadata.md) | read | Retrieves translation keys with metadata from SimpleLocalize. |
| [Update Translation Key](actions/update-translation-key.md) | update | Updates an existing translation key in SimpleLocalize. |
| [Update Translation Key by ID](actions/update-translation-key-by-id.md) | update | Updates an existing translation key by ID in SimpleLocalize. |

