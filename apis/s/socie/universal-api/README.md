# <img src="https://images.mindcloud.co/apps/icons/socie_1775152331944.png" alt="Socie logo" width="28" height="28"> Socie: Universal API

Socie is a community platform API for managing members, groups, additional fields, notifications, and import triggers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/socie/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://socie.nl
- **Vendor API docs:** https://resources.socie.nl/docs/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Additional Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Additional Field](actions/add-additional-field.md) | create |  |
| [Delete Additional Field](actions/delete-additional-field.md) | delete |  |
| [Get Additional Field](actions/get-additional-field.md) | read |  |
| [List Additional Fields](actions/list-additional-fields.md) | read |  |
| [Update Additional Field](actions/update-additional-field.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group](actions/add-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Group Import

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Importing Groups](actions/trigger-importing-groups.md) | create |  |

### Group Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Membership](actions/add-group-membership.md) | create |  |
| [Add Group Memberships in Bulk](actions/add-group-memberships-in-bulk.md) | create |  |
| [Delete Group Membership](actions/delete-group-membership.md) | delete |  |
| [Get Group Membership](actions/get-group-membership.md) | read |  |
| [List Group Memberships](actions/list-group-memberships.md) | read |  |
| [Update Group Membership](actions/update-group-membership.md) | update |  |
| [Update Group Memberships Order](actions/update-group-memberships-order.md) | update |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Member](actions/add-member.md) | create |  |
| [Add Members in Bulk](actions/add-members-in-bulk.md) | create |  |
| [Delete Member](actions/delete-member.md) | delete |  |
| [Get Member](actions/get-member.md) | read |  |
| [List Members](actions/list-members.md) | read |  |
| [Update Member](actions/update-member.md) | update |  |

### Member Import

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Importing Members](actions/trigger-importing-members.md) | create |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Send or Schedule Notification](actions/send-or-schedule-notification.md) | create |  |

