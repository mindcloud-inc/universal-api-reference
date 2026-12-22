# <img src="https://images.mindcloud.co/apps/icons/member-vault_1773500275513.png" alt="MemberVault logo" width="28" height="28"> MemberVault: Universal API

MemberVault integration for courses and enrollments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/memberVault/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://membervault.co/
- **Vendor API docs:** https://intercom.help/membervault/en/articles/6869595-api-endpoints-advanced

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memberVault/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from your MemberVault account. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Product](actions/add-user-to-product.md) | create | Adds a user to a MemberVault product, creating them if needed. |
| [Remove User from Product](actions/remove-user-from-product.md) | delete | Removes a user's access to a product in MemberVault. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user and their data from MemberVault. |

