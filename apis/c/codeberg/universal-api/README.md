# <img src="https://images.mindcloud.co/apps/icons/codeberg_1776692449644.png" alt="Codeberg logo" width="28" height="28"> Codeberg: Universal API

Codeberg is a Forgejo-powered source code hosting platform for repositories, issues, pull requests, organizations, releases, notifications, and account resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/codeberg/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://codeberg.org
- **Vendor API docs:** https://forgejo.org/docs/v13.0/user/api-usage/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activitypub

| Action | Operation | Description |
| --- | --- | --- |
| [Get ActivityPub Instance Actor](actions/get-activitypub-instance-actor.md) | read |  |

### Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Quota Artifacts](actions/list-current-user-quota-artifacts.md) | read |  |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Quota Attachments](actions/list-current-user-quota-attachments.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List User Emails](actions/list-user-emails.md) | read |  |

### Gpg Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User GPG Keys](actions/list-current-user-gpg-keys.md) | read |  |

### Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node Info](actions/get-node-info.md) | read |  |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Search Issues](actions/search-issues.md) | read |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Check New Notifications](actions/check-new-notifications.md) | read |  |
| [List Notifications](actions/list-notifications.md) | read |  |

### Oauth2 Application

| Action | Operation | Description |
| --- | --- | --- |
| [List User OAuth2 Applications](actions/list-user-oauth2-applications.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Organizations](actions/list-current-user-organizations.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Quota Packages](actions/list-current-user-quota-packages.md) | read |  |

### Public Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Public Keys](actions/list-current-user-public-keys.md) | read |  |

### Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Quota](actions/get-current-user-quota.md) | read |  |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Repositories](actions/list-current-user-repositories.md) | read |  |
| [List Starred Repositories](actions/list-starred-repositories.md) | read |  |
| [List Watched Repositories](actions/list-watched-repositories.md) | read |  |
| [Search Repositories](actions/search-repositories.md) | read |  |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Settings](actions/get-api-settings.md) | read |  |
| [Get Attachment Settings](actions/get-attachment-settings.md) | read |  |
| [Get Repository Settings](actions/get-repository-settings.md) | read |  |
| [Get UI Settings](actions/get-ui-settings.md) | read |  |

### Signing Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default GPG Signing Key](actions/get-default-gpg-signing-key.md) | read |  |
| [Get Default SSH Signing Key](actions/get-default-ssh-signing-key.md) | read |  |

### Stopwatch

| Action | Operation | Description |
| --- | --- | --- |
| [List Stopwatches](actions/list-stopwatches.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List User Teams](actions/list-user-teams.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Gitignore Templates](actions/list-gitignore-templates.md) | read |  |
| [List Label Templates](actions/list-label-templates.md) | read |  |
| [List License Templates](actions/list-license-templates.md) | read |  |

### Tracked Time

| Action | Operation | Description |
| --- | --- | --- |
| [List User Tracked Times](actions/list-user-tracked-times.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [List Blocked Users](actions/list-blocked-users.md) | read |  |
| [List Current User Followers](actions/list-current-user-followers.md) | read |  |
| [List Current User Following](actions/list-current-user-following.md) | read |  |
| [Search Users](actions/search-users.md) | read |  |

### User Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Settings](actions/get-current-user-settings.md) | read |  |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List User Actions Variables](actions/list-user-actions-variables.md) | read |  |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forgejo Version](actions/get-forgejo-version.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Current User Webhooks](actions/list-current-user-webhooks.md) | read |  |

