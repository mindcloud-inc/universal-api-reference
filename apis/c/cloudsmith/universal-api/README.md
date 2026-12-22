# <img src="https://images.mindcloud.co/apps/icons/icon_1775158275437.png" alt="Cloudsmith logo" width="28" height="28"> Cloudsmith: Universal API

Manage repositories, packages, entitlements, users, and software supply chain settings in Cloudsmith.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudsmith/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudsmith.com/
- **Vendor API docs:** https://help.cloudsmith.io/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudsmith/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Distribution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Distro](actions/get-distro.md) | read |  |
| [List Distros](actions/list-distros.md) | read |  |

### Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Format](actions/get-format.md) | read |  |
| [List Formats](actions/list-formats.md) | read |  |

### Namespace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Namespace](actions/get-namespace.md) | read |  |
| [List Namespaces](actions/list-namespaces.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Organization Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Team](actions/create-organization-team.md) | create |  |
| [Delete Organization Team](actions/delete-organization-team.md) | delete |  |
| [Get Organization Team](actions/get-organization-team.md) | read |  |
| [Update Organization Team](actions/update-organization-team.md) | update |  |

### Rate Limits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Rate Limits](actions/get-current-rate-limits.md) | read |  |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Create Repository](actions/create-repository.md) | create |  |
| [Delete Repository](actions/delete-repository.md) | delete |  |
| [Get Repository](actions/get-repository.md) | read |  |
| [List Repositories for Current User](actions/list-repositories-for-current-user.md) | read |  |
| [Update Repository](actions/update-repository.md) | update |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Basic API Connectivity](actions/check-basic-api-connectivity.md) | read |  |

