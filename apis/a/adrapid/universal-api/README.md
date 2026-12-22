# <img src="https://images.mindcloud.co/apps/icons/images-4_1775151086188.jpeg" alt="Adrapid logo" width="28" height="28"> Adrapid: Universal API

Create, export, and manage marketing banners, templates, and assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adrapid/latest
- **Category:** Marketing / Advertising
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://adrapid.com
- **Vendor API docs:** https://docs.adrapid.com/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Whitelabel](actions/get-whitelabel.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adrapid/actions/get-whitelabel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Banner

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Banner](actions/create-user-banner.md) | create | Creates a new banner for a user in Adrapid. |
| [Delete User Banner](actions/delete-user-banner.md) | delete | Deletes banners for a user in Adrapid. |
| [Get User Banner](actions/get-user-banner.md) | read | Retrieves a user banner from Adrapid. |
| [Get User Banner Zip](actions/get-user-banner-zip.md) | read | Retrieves a ZIP download URL for a user banner in Adrapid. |
| [Get User Banners Quota](actions/get-user-banners-quota.md) | read | Retrieves banner quota for a user in Adrapid. |
| [List User Banners](actions/list-user-banners.md) | read | Retrieves a user's banners from Adrapid. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Adrapid. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from Adrapid. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Image](actions/delete-user-image.md) | delete | Deletes an existing user image from Adrapid. |
| [Get User Image](actions/get-user-image.md) | read | Retrieves a user image from Adrapid. |
| [Get User Images Quota](actions/get-user-images-quota.md) | read | Retrieves image quota for a user in Adrapid. |
| [List User Images](actions/list-user-images.md) | read | Retrieves a user's images from Adrapid. |
| [Upload User Image](actions/upload-user-image.md) | create | Uploads a new image for a user in Adrapid. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Info](actions/get-api-info.md) | read | Retrieves API service information from Adrapid. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Template](actions/create-user-template.md) | create | Creates a new template for a user in Adrapid. |
| [Delete User Template](actions/delete-user-template.md) | delete | Deletes an existing user template from Adrapid. |
| [Get User Template](actions/get-user-template.md) | read | Retrieves a user template from Adrapid. |
| [Import User Template](actions/import-user-template.md) | create | Imports a template for a user in Adrapid. |
| [List User Templates](actions/list-user-templates.md) | read | Retrieves a user's templates from Adrapid. |
| [Update User Template](actions/update-user-template.md) | update | Updates an existing user template in Adrapid. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Adrapid. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Adrapid. |
| [Generate User SSO Token](actions/generate-user-sso-token.md) | read | Generates an SSO login token for a user in Adrapid. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Adrapid by ID. |
| [Get User Access Token](actions/get-user-access-token.md) | read | Retrieves a user access token from Adrapid. |
| [Get User Access URL](actions/get-user-access-url.md) | read | Retrieves editor access URLs for a user in Adrapid. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Adrapid. |
| [Refresh User Access Token](actions/refresh-user-access-token.md) | update | Refreshes a user's access token in Adrapid. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Adrapid. |

### Whitelabel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Whitelabel](actions/get-whitelabel.md) | read | Retrieves current whitelabel settings from Adrapid. |
| [Update Whitelabel](actions/update-whitelabel.md) | update | Updates existing whitelabel settings in Adrapid. |

