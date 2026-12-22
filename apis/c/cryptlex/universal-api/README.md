# <img src="https://images.mindcloud.co/apps/icons/cryptlex_1774019059547.png" alt="Cryptlex logo" width="28" height="28"> Cryptlex: Universal API

Cryptlex is a software licensing and entitlement management platform for products, licenses, activations, releases, users, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cryptlex/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cryptlex.com
- **Vendor API docs:** https://api.cryptlex.com/v3/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Activation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activation](actions/get-activation.md) | read | Retrieves an activation from Cryptlex. |
| [List Activations](actions/list-activations.md) | read | Retrieves activations from Cryptlex. |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [Create License](actions/create-license.md) | create | Creates a license in Cryptlex. |
| [Extend License](actions/extend-license.md) | update | Extends a license in Cryptlex. |
| [Get License](actions/get-license.md) | read | Retrieves a license from Cryptlex. |
| [List Licenses](actions/list-licenses.md) | read | Retrieves licenses from Cryptlex. |
| [Renew License](actions/renew-license.md) | update | Renews a license in Cryptlex. |
| [Update License](actions/update-license.md) | update | Updates an existing license in Cryptlex. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Cryptlex. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Cryptlex. |
| [List Products](actions/list-products.md) | read | Retrieves products from Cryptlex. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Cryptlex. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Create Release](actions/create-release.md) | create | Creates a release in Cryptlex. |
| [Get Release](actions/get-release.md) | read | Retrieves a release from Cryptlex. |
| [List Releases](actions/list-releases.md) | read | Retrieves releases from Cryptlex. |
| [Publish Release](actions/publish-release.md) | update | Publishes a release in Cryptlex. |

### Release Platform

| Action | Operation | Description |
| --- | --- | --- |
| [Create Release Platform](actions/create-release-platform.md) | create | Creates a release platform in Cryptlex. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in Cryptlex. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Cryptlex. |
| [List Users](actions/list-users.md) | read | Retrieves users from Cryptlex. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Cryptlex. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Cryptlex. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Cryptlex. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Cryptlex. |

