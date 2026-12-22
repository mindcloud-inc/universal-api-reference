# <img src="https://images.mindcloud.co/apps/icons/five9_1754418597631.png" alt="Five9 logo" width="28" height="28"> Five9: Universal API

Five9 through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/five9/latest
- **Category:** Support / Contact Center
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://documentation.five9.com/bundle/admin-console/page/admin-console/landing-admin-console.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Campaign Settings](actions/campaign-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/five9/actions/campaign-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainID": "string"
  }
}'
```

## Actions (6)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Campaign Settings](actions/campaign-settings.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-users.md) | create |  |
| [My User Permission's](actions/my-user-permissions.md) | read | Retrieves your user permissions from Five9. |
| [Update User](actions/update-user-info.md) | update | Updates an existing user in Five9. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Five9. |

