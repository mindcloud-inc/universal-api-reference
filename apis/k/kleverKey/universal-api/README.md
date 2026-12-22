# <img src="https://images.mindcloud.co/apps/icons/klever-key_1774644390146.png" alt="KleverKey logo" width="28" height="28"> KleverKey: Universal API

Manage users, locks, permissions, and access groups

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kleverKey/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kleverkey.com
- **Vendor API docs:** https://portal.kleverkey.com/documentation/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Access Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Access Group](actions/add-access-group.md) | create |  |
| [Get Access Group](actions/get-access-group.md) | read |  |
| [List Access Groups](actions/list-access-groups.md) | read |  |
| [Update Access Group Partially](actions/update-access-group-partially.md) | update |  |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Manage Bookings](actions/manage-bookings.md) | create |  |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invitation](actions/get-invitation.md) | read |  |
| [Invite User](actions/invite-user.md) | create |  |
| [List Invitations](actions/list-invitations.md) | read |  |
| [Resend Invitation](actions/resend-invitation.md) | update |  |

### Lock

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lock](actions/get-lock.md) | read |  |
| [List Locks](actions/list-locks.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Get Organization](actions/get-organization.md) | read |  |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Grant Permission](actions/grant-permission.md) | create |  |
| [List Permissions](actions/list-permissions.md) | read |  |
| [Revoke Permission](actions/revoke-permission.md) | delete |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add Managed User](actions/add-managed-user.md) | create |  |
| [Delete Managed User](actions/delete-managed-user.md) | delete |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update Managed User](actions/update-managed-user.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

