# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-23-as-12_1776957892452.png" alt="Unkey logo" width="28" height="28"> Unkey: Universal API

Manage API keys, identities, roles, and rate limits

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unkey/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unkey.com
- **Vendor API docs:** https://unkey.com/docs/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Roles](actions/list-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unkey/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Add key permissions](actions/add-key-permissions.md) | update | Adds permissions to an existing API key in Unkey. |
| [Add key roles](actions/add-key-roles.md) | update | Adds roles to an existing API key in Unkey. |
| [Create API key](actions/create-api-key.md) | create | Creates a new API key in Unkey. |
| [Delete API keys](actions/delete-api-keys.md) | delete | Deletes an API key from Unkey. |
| [Get API key](actions/get-api-key.md) | read | Retrieves an API key from Unkey. |
| [Get API key by hash](actions/get-api-key-by-hash.md) | read | Retrieves an API key from Unkey by hash. |
| [List API keys](actions/list-api-keys.md) | read | Retrieves API keys from Unkey for an API namespace. |
| [Remove key permissions](actions/remove-key-permissions.md) | update | Removes permissions from an existing API key in Unkey. |
| [Remove key roles](actions/remove-key-roles.md) | update | Removes roles from an existing API key in Unkey. |
| [Reroll Key](actions/reroll-key.md) | update | Rerolls an existing API key in Unkey. |
| [Set key permissions](actions/set-key-permissions.md) | update | Sets permissions for an existing API key in Unkey. |
| [Set key roles](actions/set-key-roles.md) | update | Sets roles for an existing API key in Unkey. |
| [Update key credits](actions/update-key-credits.md) | update | Updates credits for an existing API key in Unkey. |
| [Update key settings](actions/update-key-settings.md) | update | Updates settings for an existing API key in Unkey. |
| [Verify API key](actions/verify-api-key.md) | read | Verifies an API key in Unkey. |

### Api Namespace

| Action | Operation | Description |
| --- | --- | --- |
| [Create API namespace](actions/create-api-namespace.md) | create | Creates a new API namespace in Unkey. |
| [Delete API namespace](actions/delete-api-namespace.md) | delete | Deletes an API namespace from Unkey. |
| [Get API namespace](actions/get-api-namespace.md) | read | Retrieves an API namespace from Unkey. |

### Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Identity](actions/create-identity.md) | create | Creates a new identity in Unkey. |
| [Delete Identity](actions/delete-identity.md) | delete | Deletes an existing identity from Unkey. |
| [Get Identity](actions/get-identity.md) | read | Retrieves an identity record from Unkey. |
| [List Identities](actions/list-identities.md) | read | Retrieves all workspace identities from Unkey. |
| [Update Identity](actions/update-identity.md) | update | Updates an existing identity in Unkey. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Create permission](actions/create-permission.md) | create | Creates a new permission in Unkey. |
| [Delete permission](actions/delete-permission.md) | delete | Deletes an existing permission from Unkey. |
| [Get permission](actions/get-permission.md) | read | Retrieves a permission record from Unkey. |
| [List permissions](actions/list-permissions.md) | read | Retrieves all defined permissions from Unkey. |

### Rate Limit Check

| Action | Operation | Description |
| --- | --- | --- |
| [Apply multiple rate limit checks](actions/apply-multiple-rate-limit-checks.md) | read | Applies multiple rate limit checks in Unkey. |
| [Apply rate limiting](actions/apply-rate-limiting.md) | read | Applies a rate limit check in Unkey. |

### Rate Limit Override

| Action | Operation | Description |
| --- | --- | --- |
| [Delete ratelimit override](actions/delete-ratelimit-override.md) | delete | Deletes a rate limit override from Unkey. |
| [Get ratelimit override](actions/get-ratelimit-override.md) | read | Retrieves a rate limit override from Unkey. |
| [List ratelimit overrides](actions/list-ratelimit-overrides.md) | read | Retrieves rate limit overrides from Unkey. |
| [Set ratelimit override](actions/set-ratelimit-override.md) | update | Sets a rate limit override in Unkey. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create role](actions/create-role.md) | create | Creates a new role in Unkey. |
| [Delete role](actions/delete-role.md) | delete | Deletes an existing role from Unkey. |
| [Get role](actions/get-role.md) | read | Retrieves a role record from Unkey. |
| [List Roles](actions/list-roles.md) | read | Retrieves all configured roles from Unkey. |

### Verification Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query key verification data](actions/query-key-verification-data.md) | read | Retrieves key verification data from Unkey. |

