# <img src="https://images.mindcloud.co/apps/icons/screenshot-at-apr-27-14-42-59_1777311789659.png" alt="Atriomail logo" width="28" height="28"> Atriomail: Universal API

White-label email hosting and provisioning API for resellers and agencies, including mailbox, domain, forwarder, catch-all, quota, migration, and user management workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/atriomail/latest
- **Category:** Communication / Email Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://atriomail.com/
- **Vendor API docs:** https://system.atriomail.com/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atriomail/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Catch-all

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catch-All](actions/get-catch-all.md) | read |  |
| [List Catch-Alls](actions/list-catch-alls.md) | read |  |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create |  |
| [Get Domain](actions/get-domain.md) | read |  |
| [List Domains](actions/list-domains.md) | read |  |

### Forwarder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forwarder](actions/get-forwarder.md) | read |  |
| [List Forwarders](actions/list-forwarders.md) | read |  |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailbox](actions/create-mailbox.md) | create |  |
| [Delete Mailbox](actions/delete-mailbox.md) | delete |  |
| [Get Mailbox](actions/get-mailbox.md) | read |  |
| [List Domain Mailboxes](actions/list-domain-mailboxes.md) | read |  |
| [List Mailboxes](actions/list-mailboxes.md) | read |  |
| [Update Mailbox](actions/update-mailbox.md) | update |  |

### Migration

| Action | Operation | Description |
| --- | --- | --- |
| [List Migrations](actions/list-migrations.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

