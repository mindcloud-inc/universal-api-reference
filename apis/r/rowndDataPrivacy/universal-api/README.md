# <img src="https://images.mindcloud.co/apps/icons/rownd-icon_1775159638442.png" alt="Rownd Data Privacy logo" width="28" height="28"> Rownd Data Privacy: Universal API

App-scoped Rownd Data Privacy and account-management API wrapper for profiles, groups, invites, members, sessions, authentication, and OIDC clients.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rowndDataPrivacy/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rownd.io
- **Vendor API docs:** https://docs.rownd.io/api-reference/authentication/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Sample User Profile Data](actions/get-sample-user-profile-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/get-sample-user-profile-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve JWK Set](actions/retrieve-jwk-set.md) | read |  |
| [Retrieve OIDC Configuration](actions/retrieve-oidc-configuration.md) | read |  |

### Group Invites

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Invite](actions/create-group-invite.md) | create |  |
| [Delete Group Invite](actions/delete-group-invite.md) | delete |  |
| [List Group Invites](actions/list-group-invites.md) | read |  |
| [Retrieve Group Invite](actions/retrieve-group-invite.md) | read |  |
| [Update Group Invite](actions/update-group-invite.md) | update |  |

### Group Members

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Member](actions/create-group-member.md) | create |  |
| [Delete Group Member](actions/delete-group-member.md) | delete |  |
| [List Group Members](actions/list-group-members.md) | read |  |
| [Retrieve Group Member](actions/retrieve-group-member.md) | read |  |
| [Update Group Member](actions/update-group-member.md) | update |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Retrieve Group](actions/retrieve-group.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Magic Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Magic Link](actions/create-magic-link.md) | create |  |

### Oidc Clients

| Action | Operation | Description |
| --- | --- | --- |
| [Create OIDC Client](actions/create-oidc-client.md) | create |  |
| [Delete OIDC Client](actions/delete-oidc-client.md) | delete |  |
| [List OIDC Clients](actions/list-oidc-clients.md) | read |  |
| [Retrieve OIDC Client](actions/retrieve-oidc-client.md) | read |  |
| [Update OIDC Client](actions/update-oidc-client.md) | update |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Profile](actions/delete-user-profile.md) | delete |  |
| [Get Sample User Profile Data](actions/get-sample-user-profile-data.md) | read |  |
| [Insert or Update User Profile Data](actions/insert-or-update-user-profile-data.md) | create |  |
| [List User Profiles](actions/list-user-profiles.md) | read |  |
| [Retrieve User Profile](actions/retrieve-user-profile.md) | read |  |
| [Retrieve User Profile Field](actions/retrieve-user-profile-field.md) | read |  |
| [Update User Profile Data](actions/update-user-profile-data.md) | update |  |
| [Update User Profile Field](actions/update-user-profile-field.md) | update |  |

### User Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Revoke User Sessions](actions/revoke-user-sessions.md) | update |  |

