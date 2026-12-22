# <img src="https://images.mindcloud.co/apps/icons/favicon-www-postbode-nu-48x48_1776783272759.png" alt="Postbode logo" width="28" height="28"> Postbode: Universal API

Manage Postbode mailboxes and send physical letters

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postbode/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.postbode.nu
- **Vendor API docs:** https://api.postbode.nu

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mailboxes](actions/list-mailboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postbode/actions/list-mailboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Letter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Letter Draft](actions/create-letter-draft.md) | create | Creates a draft letter in a Postbode mailbox. |
| [Get Letter](actions/get-letter.md) | read | Retrieves a letter from a specific Postbode mailbox. |
| [List Letters](actions/list-letters.md) | read | Retrieves letters from a specific Postbode mailbox. |
| [Send Letter](actions/send-letter.md) | create | Creates and sends a letter from a Postbode mailbox. |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves available mailboxes from the Postbode API. |

