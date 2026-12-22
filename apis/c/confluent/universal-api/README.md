# <img src="https://images.mindcloud.co/apps/icons/confluent_1781642181914.png" alt="Confluent logo" width="28" height="28"> Confluent: Universal API

Manage Confluent Cloud resources, users, API keys, and networking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/confluent/latest
- **Category:** IT Operations / DevOps
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://confluent.cloud
- **Vendor API docs:** https://docs.confluent.io/cloud/current/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluent/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Confluent Cloud. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an existing API key from Confluent Cloud. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Confluent Cloud. |
| [Read API Key](actions/read-api-key.md) | read | Retrieves an API key from Confluent Cloud. |
| [Update API Key](actions/update-api-key.md) | update | Updates an existing API key in Confluent Cloud. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in Confluent Cloud. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an existing environment from Confluent Cloud. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from your Confluent Cloud organization. |
| [Read Environment](actions/read-environment.md) | read | Retrieves an environment from Confluent Cloud. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in Confluent Cloud. |

### Ip Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Create IP Filter](actions/create-ip-filter.md) | create | Creates a new IP filter in Confluent Cloud. |
| [Delete IP Filter](actions/delete-ip-filter.md) | delete | Deletes an existing IP filter from Confluent Cloud. |
| [List IP Filters](actions/list-ip-filters.md) | read | Retrieves IP filters from Confluent Cloud. |
| [Read IP Filter](actions/read-ip-filter.md) | read | Retrieves an IP filter from Confluent Cloud. |
| [Update IP Filter](actions/update-ip-filter.md) | update | Updates an existing IP filter in Confluent Cloud. |

### Ip Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create IP Group](actions/create-ip-group.md) | create | Creates a new IP group in Confluent Cloud. |
| [Delete IP Group](actions/delete-ip-group.md) | delete | Deletes an existing IP group from Confluent Cloud. |
| [List IP Groups](actions/list-ip-groups.md) | read | Retrieves IP groups from Confluent Cloud. |
| [Read IP Group](actions/read-ip-group.md) | read | Retrieves an IP group from Confluent Cloud. |
| [Update IP Group](actions/update-ip-group.md) | update | Updates an existing IP group in Confluent Cloud. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your Confluent Cloud account. |
| [Read Organization](actions/read-organization.md) | read | Retrieves an organization from your Confluent Cloud account. |

### Role Binding

| Action | Operation | Description |
| --- | --- | --- |
| [List Role Bindings](actions/list-role-bindings.md) | read | Retrieves role bindings from Confluent Cloud. |
| [Read Role Binding](actions/read-role-binding.md) | read | Retrieves a role binding from Confluent Cloud. |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Account](actions/create-service-account.md) | create | Creates a new service account in Confluent Cloud. |
| [Delete Service Account](actions/delete-service-account.md) | delete | Deletes an existing service account from Confluent Cloud. |
| [List Service Accounts](actions/list-service-accounts.md) | read | Retrieves service accounts from Confluent Cloud. |
| [Read Service Account](actions/read-service-account.md) | read | Retrieves a service account from Confluent Cloud. |
| [Update Service Account](actions/update-service-account.md) | update | Updates an existing service account in Confluent Cloud. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from your Confluent Cloud organization. |
| [Read User](actions/read-user.md) | read | Retrieves a user from Confluent Cloud. |

