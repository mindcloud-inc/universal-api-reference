# <img src="https://images.mindcloud.co/apps/icons/memento-database_1774529998734.png" alt="Memento Database logo" width="28" height="28"> Memento Database: Universal API

Manage Memento libraries and records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mementoDatabase/latest
- **Category:** IT Operations / Database
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mementodatabase.com
- **Vendor API docs:** https://mementodatabase.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Libraries](actions/list-libraries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-libraries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create | Creates a new entry in a Memento Database library. |
| [Delete Entry](actions/delete-entry.md) | delete | Deletes an existing entry from a Memento Database library. |
| [Get Entry](actions/get-entry.md) | read | Retrieves an entry from a Memento Database library. |
| [List Entries](actions/list-entries.md) | read | Retrieves entries from a library in Memento Database. |
| [Update Entry](actions/update-entry.md) | update | Updates an existing entry in a Memento Database library. |

### Library

| Action | Operation | Description |
| --- | --- | --- |
| [Get Library](actions/get-library.md) | read | Retrieves a library from Memento Database. |
| [List Libraries](actions/list-libraries.md) | read | Retrieves all libraries from Memento Database. |

