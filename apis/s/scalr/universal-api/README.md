# <img src="https://images.mindcloud.co/apps/icons/f59535d-small-scalr-logo-only_1774986894448.png" alt="Scalr logo" width="28" height="28"> Scalr: Universal API

Manage Terraform and OpenTofu automation with policy controls, isolated environments, and governance for cloud infrastructure.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scalr/latest
- **Category:** IT Operations / DevOps
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scalr.com/
- **Vendor API docs:** https://docs.scalr.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scalr/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Token](actions/create-access-token.md) | create | Creates a new access token in Scalr. |
| [Delete Access Token](actions/delete-access-token.md) | delete | Deletes an access token from Scalr. |
| [Get Access Token](actions/get-access-token.md) | read | Retrieves an access token from Scalr. |
| [List Access Tokens](actions/list-access-tokens.md) | read | Retrieves access tokens from Scalr. |
| [Update Access Token](actions/update-access-token.md) | update | Updates an existing access token in Scalr. |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Scalr. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Scalr. |

### Account Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Metrics](actions/get-account-metrics.md) | read | Retrieves account metrics from Scalr. |

### Account User

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Users](actions/list-account-users.md) | read | Retrieves account users from Scalr. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in Scalr. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an environment from Scalr. |
| [Get Environment](actions/get-environment.md) | read | Retrieves an environment from Scalr. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from Scalr. |
| [Lock Environment](actions/lock-environment.md) | update | Locks an environment in Scalr. |
| [Unlock Environment](actions/unlock-environment.md) | update | Unlocks an environment in Scalr. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in Scalr. |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Account](actions/create-service-account.md) | create | Creates a new service account in Scalr. |
| [Delete Service Account](actions/delete-service-account.md) | delete | Deletes a service account from Scalr. |
| [Get Service Account](actions/get-service-account.md) | read | Retrieves a service account from Scalr. |
| [List Service Accounts](actions/list-service-accounts.md) | read | Retrieves service accounts from Scalr. |

