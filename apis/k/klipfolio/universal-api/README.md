# <img src="https://images.mindcloud.co/apps/icons/klipfolio_1782741599377.png" alt="Klipfolio logo" width="28" height="28"> Klipfolio: Universal API

Manage Klipfolio users, groups, roles, dashboards, klips, datasources, and tags with your Klipfolio API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/klipfolio/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.klipfolio.com
- **Vendor API docs:** https://apidocs.klipfolio.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Default Tabs](actions/list-group-default-tabs.md) | read | Retrieves default tabs for a Klipfolio group. |
| [List Tabs](actions/list-tabs.md) | read |  |

### Datasource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source](actions/get-data-source.md) | read | Retrieves a data source from Klipfolio by ID. |
| [List Data Sources](actions/list-data-sources.md) | read | Retrieves a list of data sources from Klipfolio. |

### Datasource Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source Data](actions/get-data-source-data.md) | read | Retrieves data for a Klipfolio data source. |

### Datasource Instance Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source Instance Data](actions/get-data-source-instance-data.md) | read | Retrieves data for a Klipfolio data source instance. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Find Group By External ID](actions/find-group-by-external-id.md) | read | Finds a Klipfolio group by external ID. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Klipfolio by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from Klipfolio. |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves groups assigned to a Klipfolio user. |

### Klip

| Action | Operation | Description |
| --- | --- | --- |
| [Get Klip](actions/get-klip.md) | read | Retrieves a Klip from Klipfolio by ID. |
| [List Klips](actions/list-klips.md) | read | Retrieves a list of Klips from Klipfolio. |
| [List Klips By Data Source](actions/list-klips-by-data-source.md) | read | Retrieves Klips from Klipfolio by data source ID. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Role Permissions](actions/list-role-permissions.md) | read | Retrieves permissions for a Klipfolio role. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves the current user profile from Klipfolio. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Klipfolio by ID. |
| [List Roles](actions/list-roles.md) | read | Retrieves a list of roles from Klipfolio. |
| [List User Roles](actions/list-user-roles.md) | read | Retrieves roles assigned to a Klipfolio user. |

### Share Rights

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source Share Rights](actions/get-data-source-share-rights.md) | read | Retrieves share rights for a Klipfolio data source. |
| [Get Klip Share Rights](actions/get-klip-share-rights.md) | read | Retrieves share rights for a Klip in Klipfolio. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Klipfolio by ID. |
| [List Group Users](actions/list-group-users.md) | read | Retrieves users assigned to a Klipfolio group. |
| [List Role Users](actions/list-role-users.md) | read | Retrieves users assigned to a Klipfolio role. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Klipfolio. |

