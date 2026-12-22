# <img src="https://images.mindcloud.co/apps/icons/web-spell-checker-icon_1776344939052.png" alt="WebSpellChecker logo" width="28" height="28"> WebSpellChecker: Universal API

WebSpellChecker Cloud API for spelling, grammar, language detection, service metadata, and user-dictionary operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webSpellChecker/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webspellchecker.com
- **Vendor API docs:** https://docs.webspellchecker.com/display/WebSpellCheckerCloud/Using%2BCloud%2BWebSpellChecker%2BAPI

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Info](actions/get-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/get-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Check Spelling](actions/check-spelling.md) | read | Checks text for spelling errors in WebSpellChecker. |
| [Check Text](actions/check-text.md) | read | Checks text for spelling, grammar, and style issues in WebSpellChecker. |
| [Detect Language](actions/detect-language.md) | read | Finds likely languages for text in WebSpellChecker. |
| [Grammar Check](actions/grammar-check.md) | read | Checks text for grammar issues in WebSpellChecker. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get Info](actions/get-info.md) | read | Retrieves subscription details from WebSpellChecker. |
| [Get Language List](actions/get-language-list.md) | read |  |
| [Get Status](actions/get-status.md) | read | Retrieves application engine status from WebSpellChecker. |
| [Get Version](actions/get-version.md) | read | Retrieves application version details from WebSpellChecker. |

### User Dictionary

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Dictionary Word](actions/add-user-dictionary-word.md) | update | Adds a word to a user dictionary in WebSpellChecker. |
| [Add User Dictionary Words](actions/add-user-dictionary-words.md) | update | Adds words to a user dictionary in WebSpellChecker. |
| [Check User Dictionary](actions/check-user-dictionary.md) | read | Checks whether a user dictionary exists in WebSpellChecker. |
| [Create User Dictionary](actions/create-user-dictionary.md) | create | Creates a new user dictionary in WebSpellChecker. |
| [Delete User Dictionary](actions/delete-user-dictionary.md) | delete | Deletes an existing user dictionary from WebSpellChecker. |
| [Delete User Dictionary Word](actions/delete-user-dictionary-word.md) | update | Deletes a word from a user dictionary in WebSpellChecker. |
| [Delete User Dictionary Words](actions/delete-user-dictionary-words.md) | update | Deletes words from a user dictionary in WebSpellChecker. |
| [Edit User Dictionary Word](actions/edit-user-dictionary-word.md) | update | Replaces a word in a user dictionary in WebSpellChecker. |
| [Get User Dictionary](actions/get-user-dictionary.md) | read | Retrieves a user dictionary wordlist from WebSpellChecker. |
| [Rename User Dictionary](actions/rename-user-dictionary.md) | update | Renames a user dictionary in WebSpellChecker. |

