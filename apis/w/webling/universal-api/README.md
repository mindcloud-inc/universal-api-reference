# <img src="https://images.mindcloud.co/apps/icons/webling_1775502618507.png" alt="Webling logo" width="28" height="28"> Webling: Universal API

Manage club members, finances, events, and communication

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webling/latest
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webling.ch
- **Vendor API docs:** https://demo.webling.ch/api/1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read |  |

### Changes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Changes After Revision](actions/get-changes-after-revision.md) | read |  |
| [Get Changes Since Timestamp](actions/get-changes-since-timestamp.md) | read |  |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Debitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Debitors](actions/list-debitors.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [Get Document Content](actions/get-document-content.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Update Document](actions/update-document.md) | update |  |

### Document Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Documentgroup](actions/create-documentgroup.md) | create |  |
| [Get Documentgroup](actions/get-documentgroup.md) | read |  |
| [List Documentgroups](actions/list-documentgroups.md) | read |  |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Entries](actions/list-entries.md) | read |  |

### Entry Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Entrygroups](actions/list-entrygroups.md) | read |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read |  |

### Member Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Membergroup](actions/create-membergroup.md) | create |  |
| [List Membergroups](actions/list-membergroups.md) | read |  |

### Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Revision](actions/get-current-revision.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

