# <img src="https://images.mindcloud.co/apps/icons/favicon-5_1774987007808.png" alt="ConfigCat logo" width="28" height="28"> ConfigCat: Universal API

Manage feature flags, configs, environments, and products in ConfigCat

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/configCat/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://configcat.com/
- **Vendor API docs:** https://configcat.com/docs/api/reference/configcat-public-management-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User Details](actions/get-authenticated-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/configCat/actions/get-authenticated-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Authenticated User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User Details](actions/get-authenticated-user-details.md) | read | Retrieves authenticated user details from ConfigCat. |

### Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create Config](actions/create-config.md) | create | Creates a new config in ConfigCat. |
| [Delete Config](actions/delete-config.md) | delete | Deletes an existing config from ConfigCat. |
| [Get Config](actions/get-config.md) | read | Retrieves an existing config from ConfigCat. |
| [List Configs](actions/list-configs.md) | read | Retrieves configs from a ConfigCat product. |
| [Update Config](actions/update-config.md) | update | Updates an existing config in ConfigCat. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in ConfigCat. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an existing environment from ConfigCat. |
| [Get Environment](actions/get-environment.md) | read | Retrieves an existing environment from ConfigCat. |
| [List Environments](actions/list-environments.md) | read | Retrieves a list of environments from ConfigCat. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in ConfigCat. |

### Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Flag](actions/create-flag.md) | create | Creates a new flag in ConfigCat. |
| [Delete Flag](actions/delete-flag.md) | delete | Deletes an existing flag from ConfigCat. |
| [List Flags](actions/list-flags.md) | read | Retrieves flags from a ConfigCat config. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from ConfigCat. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in ConfigCat. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from ConfigCat. |
| [Get Product](actions/get-product.md) | read | Retrieves an existing product from ConfigCat. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from ConfigCat. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in ConfigCat. |

